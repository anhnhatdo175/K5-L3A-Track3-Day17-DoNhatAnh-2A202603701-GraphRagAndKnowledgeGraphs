# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Do Nhat Anh · **MSSV:** 2A202603701 · **Provider / model:** `LLM_PROVIDER=claude-cli`, `MODEL_STRONG=claude-sonnet-5-5`, `MODEL_FAST=claude-haiku-5-5`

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

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---:|---|---|
| "Can I use the 3D view together with map mode?" | 1 | `answer` | judge báo đủ bằng chứng |
| q24 | 4 | `search` × 3 → `follow_links(graph-nexus)` | hết `max_steps`, vẫn `sufficient=False` |
| q25 | 4 | `search` × 2 → `follow_links(graph-nexus)` → `open_page(installing-graph-nexus)` | hết `max_steps`, vẫn `sufficient=False` |

Trong 25 câu, 23 câu dừng ở bước 1; chỉ q24 và q25 (unanswerable) đi thêm. Không câu trả lời được nào cần `follow_links`.

So với flat trên 25 câu: 56 lời gọi so với 25 (+31); token vào 56.170 so với 28.304; token ra 4.605 so với 3.071. Chi phí/câu 0,0033 so với 0,0035 USD (judge của agentic chạy bằng model rẻ).

## 4. Compiled wiki

Build đủ 110 trang, 22 chủ đề, 16 trang gần trùng, 44 dòng `CONFLICT` trong `_lint.md`.

Mâu thuẫn PDF, trích từ `data/wiki/export.md`: "CONFLICT: PDF export has no dependency, because the PDF writer is built into Nexus and nothing needs installing, importing or loading [graph-nexus-features-pdf-export] vs PDF export uses PDFKit and can also use SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries] vs using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit […about-security]".

Đối chiếu trang gốc:

- `features-pdf-export`, mục Dependencies: "None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag."
- `about-security`: "Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."
- `integrations-third-party-libraries`: "PDF export uses PDFKit and can also use SVG-to-PDFKit."

Một dòng khác: mặc định của open combos là `lens` (circular) và `grid` (rectangular) [basics-combos] so với "lens là mặc định" [basics-layout-basics]. Dòng này cần đọc cùng ngữ cảnh loại combo trước khi coi là mâu thuẫn thực sự.

Chi phí index wiki: 132 lời gọi, 207.778 token vào, 83.404 token ra, 1.182 giây LLM, 0,644 USD (ước tính).

## 5. Knowledge graph

1.143 node, 4.150 cạnh.

| Node / quan hệ | Số lượng | Lớp |
|---|---:|---|
| Node `Symbol` 266, `Page` 110, `Section` 11, `Object` 11 | 398 | deterministic |
| Node thực thể: Feature 231, Option 154, Value 93, Component 72, Method 69, Library 49, Mode 47, Event 30 | 745 | LLM |
| `MENTIONS` 434, `MEMBER_OF` 415, `LINKS_TO` 347, `IN_SECTION` 110, `NEXT` 95 | 1.401 | deterministic |
| `CONFIGURED_BY` 232, `REQUIRES` 213, `PART_OF` 154, `DEFAULT_IS` 104, `ALTERNATIVE_TO` 70, `INCOMPATIBLE_WITH` 44, `IGNORES` 38, `REPLACED_BY` 21 | 876 | LLM |
| `MENTIONED_IN` 1.235, `RELATED` 638 | 1.873 | derived |

- Tỉ lệ triple bị loại: model đề xuất 876, giữ 876; sai ontology 0%, sai evidence 0%.
- 3 triple hữu ích nhất: `shading DEFAULT_IS false` ghi lại giá trị mặc định có thể truy vấn trực tiếp; `GraphNexusChart REQUIRES chart.layout` nêu bước khởi tạo cần thiết; `Font Icons CONFIGURED_BY fontFamily` nối tính năng với tùy chọn cấu hình, có evidence cụ thể.
- Triple sai lọt qua bộ lọc: `text-to-speech REQUIRES text version of charts`. Evidence chỉ nói đầu ra biểu đồ *có thể được tái sử dụng* bởi trình đọc văn bản/TTS, không nói TTS bắt buộc cần phiên bản văn bản. Bộ lọc kiểm tra ontology và evidence có trích dẫn, nhưng không phát hiện việc quan hệ `REQUIRES` diễn giải quá mạnh câu mô tả khả năng tương thích.

Mẫu ngẫu nhiên để xét (triple — evidence):

- `shading` DEFAULT_IS `false` — "`shading` | false | Shade round nodes like spheres…" [features-3d-view]
- `GraphNexusChart` REQUIRES `chart.layout` — "The components do not lay out data automatically; call chart.layout()…" [integrations-vue-reference]
- `Font Icons` CONFIGURED_BY `fontFamily` — "You can set a font family on each individual icon with the `fontFamily` property." [timeline-js-font-icons]
- `chart.on` ALTERNATIVE_TO `timebar.on` — "you can use the chart.on() and timebar.on() methods…" [basics-events-basics]
- `text-to-speech` REQUIRES `text version of charts` — "The output can be reused by a text reader or text-to-speech system." [about-accessibility]

## 6. GraphRAG

q11 trên đồ thị đầy đủ (gold: pdf-export, about-security, third-party-libraries).

| Cấu hình | Node | Cạnh | Trang gold trong ngữ cảnh | Điểm |
|---|---:|---:|---|---:|
| flat (top-6 chunk) | — | — | 3/3 | 0,5 |
| graph, hub cut-off 40 | 272 | 570 | 2/3 (thiếu about-security) | 0,5 |
| graph, bỏ cut-off | 384 | 967 | 2/3 (thiếu about-security) | chưa chấm |

6 trang graph đưa vào: features-pdf-export, basics-architecture, features-chart-export, using-with-rollup, using-with-plain-javascript, third-party-libraries.

Bỏ cut-off: số node tăng 272 → 384, 6 trang đưa vào và câu trả lời không đổi. Câu trả lời kết luận "cần PDFKit", không nêu rằng trang PDF Export nói ngược lại.

Giải thích: phép graph expansion bị chi phối bởi các node hub và ngưỡng cắt làm mất đường đi tới `about-security`, dù trang này là một trong các gold source quan trọng. Khi bỏ ngưỡng, context tăng từ 272 lên 384 node nhưng vẫn không thêm được trang gold đó; sáu trang được chọn vẫn thiên về các trang liên quan đến kiến trúc/tích hợp chung. Kết quả trả lời dựa vào các nguồn ủng hộ PDFKit nên chọn một phía của mâu thuẫn, trong khi flat top-6 tình cờ chứa đủ ba gold page nhưng cũng chỉ đạt 0,5 vì không nêu rõ xung đột.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| closed_book | 16% | 0% | 7,72 | 1,0 | 47 / 210 | 0,0022 | 0 |
| flat | 94% | 93% | 5,56 | 1,0 | 1132 / 123 | 0,0035 | 0 |
| agentic | 92% | 92% | 11,41 | 2,2 | 2247 / 184 | 0,0033 | 0 |
| wiki | 82% | 96% | 5,63 | 1,0 | 2106 / 127 | 0,0055 | 0 |
| graph | 90% | 79% | 6,06 | 1,0 | 2512 / 122 | 0,0062 | 0 |
| hybrid | 92% | 98% | 7,63 | 1,0 | 2685 / 139 | 0,0068 | 0 |

| Loại câu | closed | flat | agentic | wiki | graph | hybrid |
|---|---:|---:|---:|---:|---:|---:|
| single_hop (13) | 12% | 100% | 96% | 81% | 100% | 100% |
| multi_hop (4) | 25% | 88% | 88% | 75% | 88% | 75% |
| cross_component (3) | 0% | 100% | 100% | 67% | 67% | 100% |
| aggregation (2) | 0% | 75% | 75% | 100% | 75% | 75% |
| conflict (1) | 0% | 50% | 50% | 100% | 50% | 50% |
| unanswerable (2) | 75% | 100% | 100% | 100% | 100% | 100% |

**1. Hệ thống thắng theo loại câu.** Số liệu: wiki là hệ duy nhất đạt điểm tối đa ở q11 (conflict) và q07 (aggregation); wiki được 0 ở q09, q16; graph được 0 ở q14.
Vì sao: wiki có cấu trúc chủ đề và lint `CONFLICT` nên giữ được các nguồn trái chiều, giúp trả lời q11 đúng cách; cùng lúc đó nội dung wiki tổng hợp làm tốt câu tổng hợp q07. Nhưng câu trả lời phụ thuộc chất lượng biên soạn và liên kết chủ đề: q09, q16 cho thấy wiki vẫn bỏ sót hoặc không truy xuất được dữ kiện cụ thể. Flat/hybrid đạt kết quả ổn định hơn trên nhiều loại câu trong lần chạy này; graph có điểm yếu rõ ở q14 do truy hồi thiếu trang migration thích hợp.

**2. Recall và accuracy.** Recall cao mà vẫn sai: wiki q09 và q16 (recall 100%, điểm 0); flat q11 (recall 100%, điểm 0,5). Recall thấp và sai: graph q14 (recall 0%, điểm 0).
Nhận xét: recall đo việc lấy đúng trang nguồn, không đo việc mô hình đọc và kết hợp đúng bằng chứng. Wiki q09/q16 lấy đủ gold nhưng vẫn trả lời sai/thiếu, còn flat q11 lấy đủ ba trang mà không nhận ra phải nêu mâu thuẫn PDF; đây là lỗi tổng hợp hoặc diễn giải. Ngược lại graph q14 recall 0% cho thấy lỗi truy hồi trực tiếp: không có nguồn gold thì mô hình không thể đưa ra đáp án migration đúng. Vì thế nên xem recall cùng accuracy và kiểm tra câu trả lời, không dùng riêng recall làm đại diện chất lượng.

**3. Điểm hoà vốn.** Số câu hoà vốn = chi phí index / (chi phí/câu của flat − chi phí/câu của hệ đó). Wiki: 0,644 / (0,0035 − 0,0055); graph: 0,741 / (0,0035 − 0,0062). Cả hai mẫu số âm, nên **không bao giờ hoà vốn** về chi phí: mỗi câu hỏi của wiki và graph còn đắt hơn flat.

**4. Judge.** Kiểm tra tay 5 câu: đồng ý 5/5 với điểm judge (0,5 + 0 + 0 + 0,5 + 0,5). Đây chỉ là kiểm tra nhỏ và dùng cùng bộ đáp án; judge cùng model với generator có thể ưu ái phong cách diễn đạt/citation quen thuộc hoặc cùng mắc lỗi diễn giải, nên cần thêm người chấm độc lập và rubric cố định.

**5. Khoảng tin cậy 95%** (bootstrap 1.000 lần trên 25 câu, hiệu accuracy theo điểm %):

| So sánh | Hiệu | Khoảng 95% |
|---|---:|---|
| agentic − flat | −2 | [−6; 0] |
| wiki − flat | −12 | [−26; 2] |
| graph − flat | −4 | [−12; 0] |
| hybrid − flat | −2 | [−6; 0] |
| hybrid − graph | +2 | [−4; 12] |

Mọi khoảng đều chứa 0: chưa đủ bằng chứng hệ nào hơn hệ nào.

**Giới hạn:** 25 câu, một lần chạy, một corpus; judge cùng model với generator. Chạy qua `claude-cli` nên số token là ước lượng, và latency gồm cả thời gian khởi động CLI. Chi phí tính theo giá niêm yết đặt trong `PRICE_*`, không phải tiền thực trả (dùng gói Pro).

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn hybrid làm điểm khởi đầu, rồi tối ưu theo tập câu hỏi thực tế."*

Trong lần chạy này, hybrid đạt accuracy 92% và gold-page recall 98%, gần mức accuracy cao nhất của flat (94%) nhưng có recall tốt hơn; đổi lại chi phí mỗi câu cao nhất (0,0068 USD) và latency 7,63 giây. Nếu ưu tiên chi phí và tốc độ, flat là lựa chọn thực dụng hơn: 94%, 0,0035 USD/câu và 5,56 giây. Wiki đáng cân nhắc khi cần phát hiện mâu thuẫn trong tài liệu, nhưng accuracy chỉ 82% và chi phí index 0,644 USD; graph cũng chưa chứng minh lợi ích chi phí với accuracy 90%, recall 79% và index 0,741 USD. Mẫu 25 câu và một lần chạy còn nhỏ, nên tôi sẽ xác nhận bằng benchmark đại diện hơn trước khi chốt hệ thống cho production.
