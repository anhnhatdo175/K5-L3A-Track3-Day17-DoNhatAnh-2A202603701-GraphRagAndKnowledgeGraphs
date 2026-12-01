# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Do Nhat Anh · **MSSV:** 2A202603701 · **Provider / model:** `LLM_PROVIDER=openai` (Groq), `MODEL_STRONG=openai/gpt-oss-120b`, `MODEL_FAST=openai/gpt-oss-20b`

## 0. Đọc repo

Benchmark dùng chung `llm.chat()` và cùng cấu hình generator; mỗi câu hỏi được đo riêng. `llm.imap()` chạy tác vụ song song nhưng gom usage từ worker vào bộ đếm của luồng gọi, còn benchmark reset bộ đếm quanh từng hệ thống để không tính lẫn judge.

Một trang crawl lưu `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` và `markdown`. `prev/next` giữ thứ tự tài liệu; `links` tạo cạnh tài liệu; `symbols` tạo quan hệ page–API trong graph. Bộ câu hỏi có single-hop, multi-hop, cross-component, aggregation, conflict và unanswerable. Flat RAG có nguy cơ hụt nhất ở câu cần ghép nhiều trang và câu mâu thuẫn như q11.

## 1. Khám phá corpus

| Section | Trang |
|---|---:|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |
| **Tổng** | **110** |

Trang dài nhất là `graph-nexus-timeline-js-api` (41.246 ký tự); ngắn nhất là `examples-teammessages` (105 ký tự). Phát hiện 16 cặp gần trùng theo shingle 5 từ, Jaccard ≥ 0,5, giữa các section. Các symbol xuất hiện ở nhiều trang nhất là `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8); tiếp theo `Graph.neighbours`, `Chart.setProperties`, `Chart.options`, `Chart.expand` và `Chart.merge` (6 trang mỗi symbol).

Corpus có các trang Timeline JS/React lặp cấu trúc và API, trong khi câu trả lời nhiều bước thường nằm rải trên các trang khác section. Vì vậy, chunk đúng từ khóa vẫn có thể thiếu một nguồn cần thiết hoặc gặp hai mô tả trái nhau.

## 2. Chunking, BM25 và flat RAG

Các số dưới đây là kết quả đo đã ghi trong workspace, tính số trang gold có trong top-6 trên tổng số trang gold.

| Câu | Gold pages (viết tắt) | Fixed | Heading |
|---|---|---:|---:|
| q01 | WebGL | 1/1 | 1/1 |
| q09 | map-mode, combos | 1/2 | 1/2 |
| q10 | 3d-view, map-mode | 1/2 | 1/2 |
| q11 | pdf-export, about-security, third-party-libraries | 2/3 | 3/3 |
| q18 | deprecation-process, upgrading | 1/2 | 1/2 |
| q23 | 3 trang gold | 3/3 | 3/3 |

Trên 23 câu có gold, recall trung bình là 0,920 (fixed) và 0,935 (heading); tất cả trang gold xuất hiện ở 19/23 và 20/23 câu tương ứng. Breadcrumb giúp BM25 tìm được thuật ngữ chủ đề dù thuật ngữ đó nằm trong tiêu đề section; tách camelCase và dotted API thành token nhỏ giúp câu hỏi như `webGLSupport` khớp cả tên đầy đủ lẫn thành phần.

## 3. Agentic loop

Trace đã ghi cho câu “Can I use the 3D view together with map mode?” dừng sau một bước: judge đánh giá bằng chứng đủ và chọn `answer`. Chưa có trace kiểm chứng cho câu cần `follow_links` hoặc q24/q25. So sánh số lời gọi và token với flat chưa được benchmark.

## 4. Compiled wiki

Wiki build đủ 110 trang, 20 topic và đánh dấu 16 trang gần trùng. `out/index_costs.json` ghi 120 lời gọi, 159.201 token vào, 46.138 token ra, 1.178,2 giây LLM và chi phí ước tính 0,2504 USD. Giá dùng để tính phụ thuộc `PRICE_*` cấu hình; cần xem là ước tính, không phải báo giá Groq đã xác nhận.

Trong `data/wiki/layouts.md` có hai dòng được ghi là xung đột: “Supported layouts include Hierarchy” [examples-view3d] vs. “Layout basics support organic, sequential, and radial arrangements” [graph-nexus]; và “Lens is the default layout for arranging items inside open combos” [graph-nexus-basics-layout-basics] vs. “Default is lens for circular combos and grid for rectangular combos” [graph-nexus-basics-combos]. Dòng thứ hai cần đọc cùng ngữ cảnh loại combo trước khi kết luận là mâu thuẫn thực sự.

Wiki không ghi conflict về PDF dù các trang gốc không thống nhất: trang PDF Export nói PDF writer tích hợp, không cần cài thêm; Security nói cần import PDFKit và có thể dùng SVG-to-PDFKit; Third-party Libraries cũng nói PDF export dùng PDFKit. `_lint.md` ghi “None found” và `conflict_lines = 0`, nên bước lint/compile đã bỏ sót mâu thuẫn quan trọng này.

## 5. Knowledge graph

Kết quả deterministic-only đã ghi trong báo cáo chạy trước: 398 node và 1.557 cạnh; gồm 266 Symbol, 110 Page, 11 Section, 11 Object; các quan hệ gồm 434 MENTIONS, 415 MEMBER_OF, 347 LINKS_TO, 110 IN_SECTION, 95 NEXT và 156 RELATED. Đây là số liệu của lượt deterministic-only.

Lượt build LLM hiện tại chưa hoàn tất do Groq trả lỗi rate limit (HTTP 429). `out/triples.jsonl` có 71 triple từ 8 trang; `out/graph.json` hiện chỉ có 10 Page node. Chưa có tổng số triple bị loại theo ontology/evidence và chưa đủ dữ liệu để chọn các triple tiêu biểu hoặc đánh giá false positive. Vì thế không dùng graph hiện tại để kết luận về hiệu quả GraphRAG toàn corpus.

## 6. GraphRAG

q11 được khảo sát trên graph chưa có đầy đủ lớp LLM. Flat top-6 chứa `third-party-libraries`, `about-security`, `basics-architecture`, `graph-nexus`, `features-chart-export` và `features-pdf-export`; trong đó có cả ba trang gold. Graph với hub cut-off có 22 node/35 cạnh; bỏ cut-off tăng lên 122 node/181 cạnh. Cả hai subgraph đều chạm đủ ba trang gold, nhưng danh sách sáu trang đưa vào context chỉ giữ `features-pdf-export` ở cấu hình được ghi. Do thiếu graph đầy đủ và chưa chạy generator cho hai cấu hình, chưa thể so chất lượng câu trả lời; số node tăng mạnh khi bỏ cut-off cho thấy nguy cơ context nhiễu và phình lớn.

## 7. Benchmark

Chưa có `out/benchmark.md`; chưa chạy đủ sáu hệ thống × 25 câu. Vì vậy chưa thể báo accuracy, recall, chi phí hòa vốn hay mức đồng thuận judge bằng số liệu.

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| Chưa chạy | — | — | — | — | — | — | — |

Không thể xác định hệ thống thắng theo loại câu hoặc kết luận rằng recall giải thích accuracy. Cũng chưa kiểm tra thủ công 5 câu. Khi có benchmark, cần xem riêng q11: đưa đủ gold pages vào context không đảm bảo generator sẽ nhận diện và trình bày đúng mâu thuẫn.

Giới hạn: bộ đánh giá có 25 câu; đây là một corpus và một cấu hình model. Các giá `PRICE_*` hiện là giá cấu hình ước tính, không được xác thực cho Groq. Output graph chưa hoàn chỉnh vì rate limit; các thống kê graph LLM và kết quả GraphRAG vì thế chỉ là tạm thời.

## 8. Khuyến nghị

Với tài liệu SDK thực tế, tôi sẽ dùng heading-based retrieval làm baseline vì recall top-6 đã nhỉnh hơn fixed trong phép đo hiện có (0,935 so với 0,920), đồng thời giữ breadcrumb để truy vấn API chính xác hơn. Với câu hỏi nhiều bước, có thể bổ sung agentic retrieval sau khi đo chi phí và xác nhận trace; chưa có benchmark đủ để khẳng định nó tốt hơn flat RAG. Tôi sẽ không triển khai compiled wiki hoặc GraphRAG chỉ dựa trên lượt chạy này: wiki bỏ sót mâu thuẫn PDF, còn graph mới trích xuất được 8 trang trước khi gặp rate limit. Trước khi chọn kiến trúc, cần hoàn tất benchmark và build graph với giới hạn tốc độ phù hợp.
