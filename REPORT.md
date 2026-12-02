# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Nguyễn Văn Cường · **MSSV:** 2A202603750 · **Provider / model:** `LLM_PROVIDER=openai`, `MODEL_STRONG=gpt-4o-mini`, `MODEL_FAST=gpt-4o-mini`

## 0. Đọc repo (mục 0.1)

1. **Benchmark công bằng & cộng token giữa các thread:**
   - Benchmark công bằng vì tất cả các hệ thống (`closed_book`, `flat`, `agentic`, `wiki`, `graph`, `hybrid`) đều gọi chung hàm `chat()` trong `kb/llm.py` với cùng client, cùng model (`MODEL_STRONG` để trả lời, `MODEL_FAST` cho judge/tagging) và cùng `max_tokens` — chỉ khác phần `context` đầu vào. Ngoài ra `out/cache/llm_cache.jsonl` lưu cả độ trễ (`sec`) để các lần chạy lại từ cache vẫn giữ nguyên thời gian so sánh.
   - Khi chạy song song bằng `imap()` / `pmap()` (`ThreadPoolExecutor`), mỗi thread dùng `threading.local()` (`_local.usage`) để đếm `Usage` riêng; trong khối `finally` của worker, `child = reset_usage()` được lấy ra và cộng dồn vào `Usage` của thread cha (`parent = usage()`) thông qua `_merge(parent, child)` dưới bảo vệ của `_lock`.
2. **Metadata của một trang trong `data/raw/` & công dụng:**
   - Header YAML-like của mỗi trang gồm: `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`.
   - `prev`/`next` và `links` dùng để lần theo liên kết giữa các trang trong **agentic retrieval** (`follow_links`, Part 3) và dựng các cạnh cấu trúc trong **knowledge graph** (Part 5).
   - `symbols` là các anchor API trích xuất tất định từ liên kết `api.html#...`, dùng làm node/cạnh thực thể (`MENTIONED_IN`) trong **knowledge graph** (Part 5) mà không tốn lời gọi LLM.
3. **Các loại câu hỏi trong `data/questions.json` & dự đoán:**
   - 25 câu hỏi gồm 6 loại: `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1).
   - Dự đoán `flat` RAG sẽ thua ở các loại `multi_hop`, `cross_component`, `aggregation` (do thông tin nằm rải rác ở nhiều trang không cùng khớp từ khóa trong top-k), `conflict` (khó nhận diện mâu thuẫn giữa các nguồn) và dễ trả lời bịa ở `unanswerable`.

## 1. Khám phá corpus

| Section | Số trang |
|---|---|
| `timeline-js` | 24 |
| `timeline-react` | 21 |
| `examples` | 13 |
| `features` | 12 |
| `installing` | 10 |
| `basics` | 8 |
| `best-practices` | 7 |
| `integrations` | 6 |
| `about` | 5 |
| `graph-nexus` | 3 |
| `site` | 1 |
| **Tổng** | **110** |

Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41.246 ký tự) / `examples-teammessages` (105 ký tự) · Số cặp gần trùng: 16 · Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), `Chart.expand` (6), `Chart.merge` (6).

Nhận xét (2–4 câu): Độ dài trang trong corpus chênh lệch rất mạnh (từ 105 đến 41.246 ký tự), nên cách cắt chunk cố định dễ cắt ngang bảng/code block hoặc làm mất ngữ cảnh tiêu đề. Bên cạnh đó, tài liệu có hai nhánh lớn song song là `timeline-js` (24 trang) và `timeline-react` (21 trang) cùng nhiều symbol API lặp lại trên nhiều trang (như `Chart.load`, `Chart.layout`), khiến truy hồi ở mức chunk rời rạc dễ lấy nhầm framework hoặc bỏ sót thông tin liên kết đa trang.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| How can I check whether the user's device supports WebGL rendering in Nexus? | graph-nexus-integrations-webgl | Có | Có |
| How do I switch WebGL off and force canvas rendering, and when must I do it?| graph-nexus-integrations-webgl | Có | Có|
| What happens to self links loaded onto a chart by default, and how do I enable them?|graph-nexus-features-self-links | Có | Có | 
| Does PDF export in Nexus require any third-party library |graph-nexus-features-pdf-export, graph-nexus-about-security, graph-nexus-integrations-third-party-libraries | Không | Có |
|Are the Timeline 2.0 migration changes for the React component different from the plain JavaScript ones? | graph-nexus-timeline-react-migration, graph-nexus-timeline-js-migration | Có | Có |

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?

- Trong heading_chunks, mỗi chunk đều có tiền tố Page title > H2 > H3 ở đầu text. Nhiều section con có nội dung rất ngắn (chỉ vài dòng code hoặc câu trả lời ngắn) và không lặp lại tên tính năng/trang ở phần thân; breadcrumb giúp đưa các từ khóa chủ đề của trang và mục cha vào trực tiếp trong chunk để BM25 tính tf/idf khớp với câu hỏi.
- Đồng thời, chunk cắt theo section giữ trọn ngữ nghĩa của một mục thay vì cắt ngang giữa chừng (1200 ký tự) như fixed_chunks, hạn chế nhiễu độ dài (|D| / avgdl) và giúp các mục ngắn nhưng đúng trọng tâm đạt điểm BM25 cao hơn.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| `q01` (dừng ngay bước 1) | 1 | `answer()` | `sufficient=True` ngay bước 1 |
| `q14` *(nhiều bước; model chọn `search` thay vì `follow_links`)* | 3 | `search("Timeline 2.0 migration React vs JavaScript differences")` (`+1`) → `search("Timeline 2.0 migration differences React plain JavaScript")` (`+1`) → `search("Timeline 2.0 migration differences React plain JavaScript comparison")` (`+0`) | Bị kẹt (`added=0`, không thêm được bằng chứng mới), `sufficient=False` |
| `q24` | 3 | `search("Nexus license cost")` (`+3`) → `search("Nexus license cost per developer seat")` (`+1`) → `search("Nexus license cost per developer seat")` (`+0`) | Bị kẹt (`added=0`, lặp lại truy vấn do docs không có thông tin giá), `sufficient=False` |

*(Ghi chú: trong các câu thử nghiệm `q01`, `q11`, `q14`, `q24`, controller trên model hiện tại ưu tiên `search` và chưa gọi `follow_links`; riêng `q11` dừng ở bước 1 do `search` thêm `0` mục mới.)*

Agentic tốn thêm bao nhiêu lời gọi LLM / token so với flat?
- `flat` luôn tốn **1 lời gọi LLM** cho mỗi câu (`generate`), trong khi `agentic` tốn thêm **`steps` lời gọi `judge`** (tổng **`steps + 1`** lời gọi/câu).
- Số đo thực tế trên 4 câu chạy thử (`q01`, `q11`, `q14`, `q24`):
  - `q01` (1 bước): `flat` **1 call** (549 in / 265 out) → `agentic` **2 calls** (870 in / 453 out), tốn thêm **+1 call, +321 in / +188 out**.
  - `q11` (1 bước): `flat` **1 call** (823 in / 448 out) → `agentic` **2 calls** (1.313 in / 537 out), tốn thêm **+1 call, +490 in / +89 out**.
  - `q14` (3 bước): `flat` **1 call** (1.068 in / 497 out) → `agentic` **4 calls** (4.410 in / 590 out), tốn thêm **+3 calls, +3.342 in / +93 out**.
  - `q24` (3 bước): `flat` **1 call** (905 in / 153 out) → `agentic` **4 calls** (4.542 in / 280 out), tốn thêm **+3 calls, +3.637 in / +127 out**.
- Trung bình trên 4 câu này: `agentic` tốn **3,0 calls** (2.784 in / 465 out) so với `flat` **1,0 call** (836 in / 341 out), tức tăng thêm **+2,0 calls/câu** và khoảng **+1.948 input tokens/câu** (+124 output tokens/câu) do mỗi vòng `judge` đều phải đọc lại toàn bộ `evidence` tích luỹ.

## 4. Compiled wiki

- Dòng `CONFLICT:` tìm được (trích nguyên văn) và kết quả kiểm tra trên trang gốc: `data/wiki/_lint.md` ghi `None found.` (`conflict_lines: 0`) do `gpt-4.1-mini` không xuất đúng tiền tố `CONFLICT:` ở mục `## Conflicts and caveats`. Tuy nhiên khi kiểm tra trong `data/wiki/export.md`, hai tuyên bố mâu thuẫn vẫn xuất hiện cạnh nhau: `PDF export is built into Nexus with no additional dependencies; it uses PDFKit and SVG-to-PDFKit libraries under the hood. [graph-nexus-features-pdf-export][graph-nexus-integrations-third-party-libraries]` đối lập với `PDF export requires updated versions of pdfkit.standalone.js and svg-to-pdfkit.js libraries for correct functionality. [graph-nexus-installing-upgrading]` (khớp với mâu thuẫn trên các trang gốc `data/raw/`).
- Chi phí index wiki (`out/index_costs.json`): **22** lời gọi (pha `compile` 22 chủ đề), **68.680** token vào / **24.932** token ra (ước tính `0.3867` USD theo giá placeholder). *(Lưu ý: `out/index_costs.json` reset bộ đếm sau bước chuẩn bị nên chỉ ghi nhận 22 calls `compile_topic` của `MODEL_STRONG`; pha `enrich` trước đó gọi thêm `page_notes` trên 110 trang.)*

## 5. Knowledge graph

Tổng hợp đồ thị đã build (`out/graph.json`): **1.175 nodes**, **4.606 edges** (chi phí tầng LLM: `106` calls mới, `114.057` token vào / `57.630` token ra, `0.8044` USD).

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| **Nodes:** `Symbol` / `Page` / `Section` / `Object` | 266 / 110 / 11 / 11 | `deterministic` |
| **Nodes:** `Value` / `Option` / `Feature` / `Method` / `Library` / `Component` / `Event` / `Mode` | 216 / 166 / 133 / 90 / 77 / 57 / 28 / 10 | `llm` |
| **Edges:** `MENTIONS` / `LINKS_TO` / `MEMBER_OF` / `IN_SECTION` / `NEXT` | 434 / 347 / 256 / 110 / 95 | `deterministic` |
| **Edges:** `CONFIGURED_BY` / `REQUIRES` / `DEFAULT_IS` / `PART_OF` / `ALTERNATIVE_TO` / `IGNORES` / `INCOMPATIBLE_WITH` / `REPLACED_BY` | 409 / 159 / 142 / 134 / 60 / 32 / 30 / 25 | `llm` |
| **Edges:** `MENTIONED_IN` / `RELATED` | 1.341 / 1.032 | `derived` |

- Tỉ lệ triple bị loại (trên **1.013** triple thô từ LLM, giữ lại **991**): sai ontology **0,9%** (`9/1.013`), sai evidence **1,3%** (`13/1.013`).
- 3 triple hữu ích nhất:
  1. `3D view -[INCOMPATIBLE_WITH]-> map mode` (`graph-nexus-features-3d-view`)
  2. `selfLinks -[DEFAULT_IS]-> false` (`graph-nexus-features-self-links`)
  3. `GraphNexus.mode -[CONFIGURED_BY]-> Canvas` (`graph-nexus-integrations-webgl`)
- 1 triple sai lọt qua bộ lọc, và vì sao lọt: `Nexus -[REPLACED_BY]-> text-to-speech capabilities` (`graph-nexus-about-accessibility`, evidence: `"Nexus does not have built-in text-to-speech capabilities."`). Triple này lọt vì `REPLACED_BY` thuộc tập `RELATIONS`, `head`/`tail` đều khác rỗng, và câu trích dẫn có mặt nguyên văn trên trang (`evidence_ok() == True`); bộ lọc chỉ kiểm tra hợp lệ ontology và sự tồn tại của câu trích dẫn chứ không kiểm tra ngữ nghĩa phủ định của câu.

## 6. GraphRAG

- `q11`: Subgraph mở rộng đạt **343 nodes, 835 edges**; 6 trang được đưa vào context (`MAX_PAGES=6`) là: `graph-nexus-about-security`, `graph-nexus-about-accessibility`, `graph-nexus-basics-architecture`, `graph-nexus-timeline-react-export`, `graph-nexus-about-performance`, `graph-nexus-integrations-third-party-libraries`. So với top-6 của `flat` (`graph-nexus-integrations-third-party-libraries`, `graph-nexus-about-security`, `graph-nexus-basics-architecture`, `graph-nexus`, `graph-nexus-features-chart-export`, `graph-nexus-features-pdf-export`): `flat` lấy đủ cả 3 gold page của `q11` (gồm `graph-nexus-features-pdf-export`), còn `graph` giữ 2 gold page (`about-security`, `third-party-libraries`) và kéo thêm các trang chung chủ đề export/performance (`timeline-react-export`, `about-accessibility`, `about-performance`) nhưng thiếu `features-pdf-export`.
- Bỏ hub cut-off (`HUB_DEGREE = 10^9` thay vì `40`): subgraph phình từ **343 nodes / 835 edges** lên **612 nodes / 1.837 edges** (tăng gần gấp đôi), các trang đầu ra gần như không đổi nhưng kéo thêm nhiều nút nhiễu bậc cao và có nguy cơ làm loãng `MAX_FACTS=40`; chất lượng câu trả lời cho `q11` không cải thiện (vẫn chỉ kết luận cần PDFKit và chưa nêu mâu thuẫn).

## 7. Benchmark

Bảng chính từ `out/benchmark.md` (25 câu · `gpt-4o-mini`, 0 errors):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 24% | 0% | 1.84 | 1.0 | 52 / 72 | 0.0008 | 0 |
| flat | 90% | 93% | 1.46 | 1.0 | 1005 / 64 | 0.0026 | 0 |
| agentic | 88% | 92% | 3.22 | 2.2 | 1817 / 106 | 0.0023 | 0 |
| wiki | 78% | 93% | 1.36 | 1.0 | 1759 / 46 | 0.0040 | 0 |
| graph | 84% | 71% | 1.62 | 1.0 | 2503 / 55 | 0.0056 | 0 |
| hybrid | 88% | 96% | 1.55 | 1.0 | 2722 / 64 | 0.0061 | 0 |

1. **Hệ thống thắng ở từng loại câu, và vì sao:**
   - `single_hop` (n=13): `flat` và `graph` dẫn đầu (**92%**), vượt trội `closed_book` (19%) vì tài liệu SDK hư cấu không nằm trong dữ liệu huấn luyện.
   - `multi_hop` (n=4): `flat`, `agentic` và `hybrid` cùng đạt **100%** (nhờ các chunk liên quan đều lọt vào top-k/bước tìm kiếm bổ sung, ví dụ `q06`, `q17`, `q18`, `q23`), trong khi `wiki` (62%) và `graph` (75%) đôi khi thiếu chi tiết cụ thể khi bị tóm tắt.
   - `cross_component` (n=3): `agentic`, `wiki` và `hybrid` đạt **100%** (vượt `flat` 83% và `graph` 67%); điển hình ở `q14` (so sánh migration Timeline React vs JS), `agentic`/`wiki`/`hybrid` đạt `1.0` còn `flat` chỉ `0.5` và `graph` `0.0`.
   - `aggregation` (n=2): `flat`, `wiki`, `graph` đạt **75%** (cao hơn `agentic`/`hybrid` 50% chủ yếu do `q21` bị judge chấm khắt khe).
   - `conflict` (n=1, `q11`): tất cả hệ thống có truy hồi đều đạt **50%** (0.5) vì đều trả về một phía thay vì chỉ rõ mâu thuẫn giữa `features-pdf-export` và `installing-upgrading`.
   - `unanswerable` (n=2, `q24`, `q25`): cả 5 hệ thống RAG đạt **100%** nhờ `ANSWER_SYSTEM` yêu cầu từ chối khi context không có thông tin (`closed_book` chỉ 50% do bịa ở `q25`).
2. **Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai:**
   - Recall giải thích phần lớn sự chênh lệch giữa `closed_book` (0% recall → 24% acc) với các hệ thống RAG (71–96% recall → 78–90% acc), nhưng **recall cao không đảm bảo accuracy 100%**.
   - Ví dụ thực tế đạt `recall = 1.0` nhưng bị chấm điểm thấp: `flat` ở `q11` (`score=0.5`, đủ cả 3 gold page nhưng model chọn một phía thay vì nêu mâu thuẫn), `wiki` ở `q05` (`score=0.5`, tóm tắt thêm ý ngoài reference), và `agentic` ở `q21` (`score=0.0`, `recall=1.0`, liệt kê đầy đủ 17 ngôn ngữ nhưng bị judge trừ điểm).
3. **Điểm hoà vốn của `wiki` / `graph` (cách tính và kết quả):**
   - Công thức: $\text{Break-even } N = \frac{\text{Index cost}}{\text{cost/q (baseline)} - \text{cost/q (indexed)}}$.
   - Với cấu hình hiện tại, chi phí mỗi câu của `wiki` (**0.0040** USD/q, `1759` token vào) và `graph` (**0.0056** USD/q, `2503` token vào) đều **cao hơn** `flat` (**0.0026** USD/q, `1005` token vào) và `agentic` (**0.0023** USD/q). Do mẫu số âm, `wiki` (tốn thêm `0.3867` USD index) và `graph` (tốn thêm `0.8044` USD index) **không có điểm hoà vốn về chi phí token** so với `flat` trừ khi rút gọn context đầu vào nhỏ hơn `flat`.
4. **Kiểm tra tay 5 câu (`flat q11`, `flat q14`, `agentic q21`, `hybrid q02`, `wiki q05`):**
   - Đồng ý với judge **2/5** (`flat q11`, và mức 0.5 tương đối ở `flat q14`). Không đồng ý rõ nhất ở `agentic q21` (`score=0.0` dù liệt kê đủ 17 ngôn ngữ thỏa mãn `"at least five"`) và `hybrid q02` (`score=0.5` vì bị phạt "thừa thông tin" dù câu hỏi hỏi rõ `"and when must I do it?"`).
   - Thiên lệch khi judge dùng cùng model với generator (`gpt-4o-mini`): judge có xu hướng so khớp câu chữ cứng nhắc theo `expected` (phạt các chi tiết đúng nhưng dư ở `q02`, `q05`, `q14`) và đánh giá sai ràng buộc số lượng ở `q21`.

Giới hạn của kết quả: cỡ mẫu nhỏ (25 câu, đặc biệt `conflict` chỉ có n=1, `aggregation` n=2, `unanswerable` n=2), mới chạy 1 lần với một model nhỏ (`gpt-4o-mini`), và giá token trong `PRICE_*` đang dùng giá placeholder (`strong 2/10`, `fast 0.1/0.5` USD/1M tokens) chứ chưa phải đơn giá thực của `gpt-4o-mini`.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **`flat` (heading chunking + BM25, kết hợp `hybrid` cho các luồng tra cứu đa thành phần)** vì `flat` đạt accuracy cao nhất (**90%**, recall **93%**) với độ trễ thấp (**1,46s**), chỉ **1,0 call/câu** và chi phí thấp (**0,0026 USD/q**), không tốn chi phí dựng/cập nhật index như `wiki` (`0,3867` USD) hay `graph` (`0,8044` USD). Khi cần tăng độ phủ cho câu hỏi `cross_component` hoặc `multi_hop`, tôi sẽ bổ sung **`hybrid`** (đạt recall cao nhất **96%**, `100%` ở cả `cross_component` và `multi_hop`, độ trễ **1,55s**), thay vì dùng `agentic` (chậm hơn gấp đôi: **3,22s**, **2,2 calls/q**) cho mọi truy vấn."*
