# Báo cáo Lab Day 17 — Agent Knowledge Base

**Nguyễn Văn Đăng** · **MSSV 2A202603371** · `codex-cli` · Strong và fast đều dùng `gpt-6.2-sol`

## 0. Đọc repo (mục 0.1)

Sáu hệ thống dùng cùng 25 câu hỏi và model mạnh để sinh đáp án. Năm hệ thống có truy xuất dùng chung prompt yêu cầu trích nguồn và nêu mâu thuẫn. `closed_book` dùng prompt riêng cho baseline. `llm.imap()` gom `Usage` của từng worker vào luồng gọi dưới khóa. Benchmark chụp usage của hệ thống trước khi gọi bộ chấm.

Front matter lưu `url`, `title`, `section`, `prev`, `next`, `links` và `symbols`. Bộ đọc lấy `slug` từ tên tệp. `prev` và `next` hỗ trợ điều hướng khi crawl. `next` và `links` được dùng trong công cụ `follow_links` và tạo cạnh `NEXT`/`LINKS_TO`. `symbols` tạo cạnh `MENTIONS` và hỗ trợ khớp API.

Bộ đề gồm 13 câu một bước, 4 câu nhiều bước, 3 câu liên thành phần, 2 câu tổng hợp, 1 câu mâu thuẫn và 2 câu ngoài tài liệu. Giả thuyết trước khi chạy là flat dễ bỏ sót nguồn thứ hai ở câu liên thành phần hoặc mâu thuẫn.

## 1. Khám phá corpus

| Section | Trang | Section | Trang |
|---|---:|---|---:|
| `about` | 5 | `basics` | 8 |
| `best-practices` | 7 | `examples` | 13 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `integrations` | 6 |
| `site` | 1 | `timeline-js` | 24 |
| `timeline-react` | 21 | **Tổng** | **110** |

Theo số ký tự của thân Markdown, trang dài nhất là `graph-nexus-timeline-js-api` (41.246) và ngắn nhất là `examples-teammessages` (105). `Chart.load` xuất hiện trên 12 trang, `Chart.layout` trên 10 và `Chart.foreground` trên 8. Có 16 cặp gần trùng giữa các section theo Jaccard trên shingle 5 từ, ngưỡng 0,5. Cặp Timeline JS/React về Handling Time đạt 0,978. Các bản gần trùng có thể chiếm nhiều vị trí top-k, trong khi một câu như q11 cần thêm chỗ cho nguồn có phát biểu ngược lại.

## 2. Chunking, BM25, flat RAG

| Câu | Trang gold | `fixed` top 6 | `heading` top 6 |
|---|---|---:|---:|
| q01 | `graph-nexus-integrations-webgl` | 1/1 | 1/1 |
| q03 | `graph-nexus-basics-layout-basics` | 1/1 | 1/1 |
| q06 | `graph-nexus-features-self-links`, `graph-nexus-features-graph-centrality` | 2/2 | 2/2 |
| q09 | `graph-nexus-basics-map-mode`, `graph-nexus-basics-combos` | 1/2 | 1/2 |
| q11 | `graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries` | 2/3 | 3/3 |
| q14 | `graph-nexus-timeline-react-migration`, `graph-nexus-timeline-js-migration` | 2/2 | 2/2 |

Với BM25 và 23 câu có gold, cả hai lấy được ít nhất một nguồn ở 23/23 câu. `heading` lấy đủ nguồn ở 20/23 câu, so với 19/23 của `fixed`. Recall trung bình lần lượt là 93,5% và 92,0%. Breadcrumb giữ tên chủ đề cho mỗi đoạn, kể cả đoạn ngắn như `PDF Export > Dependencies`. Với q11, đoạn từ trang PDF Export thực sự lọt top 6 là `Introduction`. Tokenizer giữ tên API đầy đủ lẫn các phần từ khóa như `web`, `gl` và `support`.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 | 1 | `answer` | Đủ bằng chứng về API WebGL ở lượt đầu |
| Trang kế tiếp của Loading Data, ngoài benchmark | 4 | `open_page` → `search` → `follow_links` → `open_page` | Hết lượt. Metadata chỉ tới Map Mode, trang đó cho thấy `chart.map().show()` |
| q24 | 4 | `search` → `search` → `follow_links` → `open_page` | Hết lượt và trả lời rằng tài liệu thiếu giá giấy phép |

Trung bình trên 25 câu, `agentic` dùng 2,28 lời gọi và khoảng 2.349/85 token vào/ra. `flat` dùng 1 lời gọi và 1.137/53 token. Agentic tốn thêm 1,28 lời gọi, khoảng 1.212 token vào và 33 token ra mỗi câu. Ở q11, bộ kiểm tra dừng ngay khi thấy một phía của mâu thuẫn, dẫn đến điểm 0,5.

## 4. Compiled wiki

Wiki biên dịch 22 chủ đề, gộp 16 trang gần trùng và ghi 28 dòng cảnh báo trong `_lint.md`. Trang `export.md` sinh dòng sau.

> CONFLICT: The PDF writer is built in and requires no extra installation, import or script tag [graph-nexus-features-pdf-export] vs PDF export requires importing PDFKit and can also use SVG-to-PDFKit [graph-nexus-about-security] [graph-nexus-integrations-third-party-libraries]

Đối chiếu trang [PDF Export](data/raw/graph-nexus-features-pdf-export.md#dependencies), [Security](data/raw/graph-nexus-about-security.md) và [Third-party Libraries](data/raw/graph-nexus-integrations-third-party-libraries.md) xác nhận cả hai phát biểu có thật. Chi phí lập chỉ mục ước tính là **0,0558 USD** cho 132 lượt, khoảng 244.378 token vào và 62.676 token ra.

## 5. Knowledge graph

| Lớp | Node mới theo loại | Cạnh theo quan hệ |
|---|---|---|
| Metadata | Page 110, Section 11, Symbol 266, Object 11 | `IN_SECTION` 110, `NEXT` 95, `LINKS_TO` 347, `MENTIONS` 434, `MEMBER_OF` 256 |
| LLM | Feature 236, Option 122, Value 116, Component 91, Method 51, Library 40, Event 29, Mode 28 | `CONFIGURED_BY` 234, `PART_OF` 209, `REQUIRES` 145, `DEFAULT_IS` 104, `ALTERNATIVE_TO` 58, `IGNORES` 36, `INCOMPATIBLE_WITH` 34, `REPLACED_BY` 12 |
| Suy ra | 0 | `MENTIONED_IN` 1.188, `RELATED` 596 |

Đồ thị đầy đủ có **1.111 node và 3.858 cạnh**. Chạy `--no-llm` cho 398 node và 1.398 cạnh, gồm 1.242 cạnh metadata và 156 cạnh `RELATED`. Trong 832 triple đề xuất, bộ lọc loại **0/832 vì ontology** và **0/832 vì evidence**. Chi phí lập chỉ mục graph ước tính là 0,0410 USD cho 110 lượt, khoảng 147.085 token vào và 52.504 token ra.

Ba triple hữu ích là `map mode → REQUIRES → Leaflet.js` từ Map Mode, `view3d → INCOMPATIBLE_WITH → map mode` từ 3D View và `PDF export → REQUIRES → PDFKit` từ Security. Triple PDFKit giữ được một phía của nguồn mâu thuẫn nên cần đọc cùng tài liệu PDF Export.

Một triple sai lọt qua bộ lọc là `lens → PART_OF → lens` từ [Timeline JS Migration](data/raw/graph-nexus-timeline-js-migration.md). Trích dẫn có thật và nói sự kiện `lens` trả về ID thực thể ở tâm lens. Chuẩn hóa theo tên gộp hai nghĩa vào một node, tạo cạnh tự nối và đánh mất hành vi trả về ID.

## 6. GraphRAG

Ở q11, seed có `PDF export`, `export`, `Nexus` và ba trang BM25. Đồ thị con chạm cả ba trang gold. Sáu đoạn được chọn đến từ PDF Export, Chart Export, Graph Nexus, Upgrading, Timeline React Export và Security. Third-party Libraries xuất hiện qua fact có trích nguồn. Top 6 của flat gồm Third-party Libraries, Security, Architecture, Graph Nexus, Chart Export và PDF Export. Hai hệ thống đều lấy `Introduction` từ PDF Export, bỏ sót đoạn `Dependencies` và đạt 0,5 điểm.

Khi bỏ ngưỡng hub 40, đồ thị con tăng từ 172 lên 345 node và từ 362 lên 892 cạnh. Số node trang tăng từ 48 lên 94. Sáu trang được chọn và tập nguồn gold giữ nguyên sau khi xếp hạng ngữ cảnh. Câu trả lời vẫn chỉ nêu yêu cầu PDFKit và được 0,5 điểm.

## 7. Benchmark

Đã chạy đủ 6 hệ thống × 25 câu. Bảng theo nhóm và điểm từng câu có trong [benchmark.md](out/benchmark.md).

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 36% | 0% | 9.37 | 1.0 | 67 / 41 | 0.0000 | 0 |
| flat | 84% | 93% | 9.35 | 1.0 | 1137 / 53 | 0.0001 | 0 |
| agentic | 88% | 92% | 23.29 | 2.3 | 2349 / 85 | 0.0003 | 0 |
| wiki | 74% | 98% | 11.86 | 1.0 | 1678 / 61 | 0.0002 | 0 |
| graph | 78% | 93% | 12.37 | 1.0 | 2705 / 43 | 0.0003 | 0 |
| hybrid | 82% | 98% | 13.51 | 1.0 | 2769 / 49 | 0.0003 | 0 |

**Theo loại câu.** Agentic dẫn ở một bước (92,3%) và liên thành phần (83,3%). Ở q09, truy xuất của agentic và flat cùng có recall 50%, nhưng agentic còn nêu được rằng không thể mở combo trong map mode. Wiki dẫn ở câu mâu thuẫn q11 nhờ đưa hai phát biểu vào cùng chủ đề. Flat, agentic và hybrid đồng hạng ở nhiều bước (87,5%). Flat, agentic, graph và hybrid đồng hạng ở tổng hợp (75%). Cả năm hệ thống có retrieval đều từ chối đúng hai câu ngoài tài liệu. Trên nhóm nhiều bước, liên thành phần và mâu thuẫn, flat và hybrid đạt 75%, graph đạt 68,75%. Kết quả chưa đạt ngưỡng bonus +15 điểm phần trăm.

**Recall và accuracy.** Q11 cho thấy đủ trang gold vẫn có thể thiếu đoạn quyết định. Wiki đạt recall 100% nhưng trả lời q09 sai, trong khi agentic đạt điểm tối đa với recall 50%. Một trang cũng có thể chứa đủ cả ba ý để trả lời, dù bộ gold liệt kê thêm nguồn.

**Hòa vốn.** Số câu để hòa vốn bằng chi phí lập chỉ mục chia cho chênh lệch chi phí mỗi câu so với flat, khi chênh lệch tiết kiệm dương. Theo giá giả định, flat tốn khoảng 0,000140 USD/câu, wiki 0,000198 và graph 0,000292. Cả wiki và graph đều tốn thêm chi phí mỗi câu trong cấu hình này nên chưa có điểm hòa vốn với flat.

**Đối chiếu 5 câu.** Trợ lý đối chiếu đáp án tham chiếu để người học kiểm lại. Kết quả khớp 5/5 với benchmark. Flat/q07 đạt 0,5 vì thiếu betweenness. Agentic/q09 đạt 1 vì đủ ba hành vi. Wiki/q11 đạt 1 vì nêu hai phía. Flat/q12 đạt 0,5 vì thiếu gợi ý SVG trong đáp án tham chiếu, dù câu hỏi trực tiếp chỉ hỏi font và ký tự. Hybrid/q25 đạt 1 theo quy tắc từ chối. Judge cùng model với generator có thể ưu tiên lối diễn đạt quen thuộc hoặc câu dài chứa nhiều ý trùng đáp án.

**Độ bất định.** Bootstrap ghép cặp 1.000 mẫu có hoàn lại từ 25 câu, seed 17. Khoảng tin cậy 95% của chênh lệch so với flat, theo điểm phần trăm, là agentic **+4 [−2, +12]**, wiki **−10 [−22, +2]**, graph **−6 [−18, +4]**, hybrid **−2 [−10, +6]**. Các khoảng đều chứa 0. Một câu đạt thêm 0,5 điểm đã dịch trung bình 2 điểm phần trăm. Đây là một cấu hình model trên bộ đề nhỏ. Codex CLI ước lượng token từ số ký tự, giá giả định là 0,10/0,50 USD mỗi triệu token vào/ra và độ trễ khi lấy cache dùng thời gian ghi từ lần gọi gốc.

## 8. Khuyến nghị

Với tài liệu SDK tương tự, tôi chọn flat làm mặc định vì đạt 84% với độ trễ trung bình 9,35 giây và chi phí mỗi câu thấp nhất trong các hệ thống có retrieval. Tôi dùng agentic cho câu liên thành phần khi chấp nhận được độ trễ cao hơn, rồi kiểm tra mức cải thiện trên tập lớn hơn. Tôi ưu tiên wiki cho các chủ đề có nhiều tài liệu bất nhất như PDF export và kiểm chứng thêm trên nhiều ca mâu thuẫn trước khi đầu tư lập chỉ mục toàn bộ.
