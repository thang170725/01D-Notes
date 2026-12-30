GroundingDINO là một mô hình AI dùng để phát hiện đối tượng trong hình ảnh (Object Detection) dựa trên mô tả bằng ngôn ngữ tự nhiên (Text Prompt).

Nói đơn giản: Bạn chỉ cần nhập tên hoặc mô tả vật thể muốn tìm, AI sẽ tự xác định vị trí vật thể đó trong ảnh và vẽ bounding box (khung bao quanh).
1. GroundingDINO hoạt động như thế nào?
Ví dụ, bạn đưa vào một hình ảnh camera giám sát và nhập prompt:
person, car, bicycle, helmet, dog
GroundingDINO sẽ:
- Tìm người (person).
- Tìm ô tô (car).
- Tìm xe đạp (bicycle).
- Tìm mũ bảo hiểm (helmet).
- Tìm chó (dog).
- Trả về tọa độ bounding box và độ tin cậy của từng đối tượng.
12
Điểm đặc biệt là bạn không nhất thiết phải huấn luyện lại mô hình khi muốn tìm một loại đối tượng mới. Bạn có thể thay đổi mô tả văn bản đầu vào.
2. GroundingDINO khác YOLO như thế nào?
Đây là điểm quan trọng nếu bạn đang phát triển hệ thống AI camera.
Tiêu chí	YOLO	GroundingDINO
Cách nhận diện	Các class đã được huấn luyện	Mô tả bằng văn bản
Nhận diện người	Có	Có
Nhận diện ô tô	Có	Có
Tìm đối tượng tùy ý	Hạn chế theo class	Linh hoạt hơn
Tốc độ	Thường rất nhanh	Thường chậm hơn
Ứng dụng realtime	Rất phù hợp	Tùy cấu hình phần cứng
Ví dụ:
- YOLO: Nhận diện người, xe máy, ô tô theo các class được huấn luyện.
- GroundingDINO: Bạn có thể yêu cầu tìm "a person wearing a red helmet" (một người đang đội mũ bảo hiểm màu đỏ).
Lưu ý: GroundingDINO có thể tìm đối tượng theo mô tả nhưng không đảm bảo hiểu chính xác mọi thuộc tính, màu sắc hoặc mối quan hệ trong câu.
3. GroundingDINO thường kết hợp với SAM như thế nào?
Một ứng dụng rất phổ biến là kết hợp GroundingDINO với Segment Anything Model (SAM).
zerotomastery.io
Quy trình:
1. GroundingDINO: Tìm đối tượng và trả về bounding box.
2. SAM: Sử dụng bounding box để phân đoạn chính xác vùng đối tượng (segmentation mask).
3. Kết quả: Có thể tách riêng từng đối tượng khỏi hình ảnh.
Ví dụ camera phát hiện người đi vào khu vực cấm:
- GroundingDINO tìm người.
- SAM tách vùng người khỏi nền.
- Hệ thống xử lý tiếp để xác định người có đi vào vùng cấm hay không.
4. GroundingDINO có thể ứng dụng vào dự án camera AI không?
Có, rất phù hợp cho một số bài toán
Một số ứng dụng:
- Camera giám sát: Tìm người, phương tiện, vật thể bất thường.
- Nhà máy: Tìm công nhân, mũ bảo hộ, áo phản quang.
- Bãi đỗ xe: Tìm ô tô, xe máy, vị trí phương tiện.
- An ninh: Tìm hành lý, ba lô hoặc vật thể bị bỏ quên.
Tuy nhiên, nếu cần xử lý video realtime với nhiều camera, bạn nên cân nhắc YOLO làm mô hình phát hiện chính vì GroundingDINO thường tốn tài nguyên và có độ trễ cao hơn.
5. Kiến trúc kết hợp đề xuất
Camera IP / Video Stream
RTSP hoặc video đầu vào
YOLO
Phát hiện đối tượng realtime
GroundingDINO
Tìm kiếm đối tượng theo mô tả khi cần
SAM
Phân đoạn đối tượng
Business Logic
Cảnh báo, lưu ảnh, thống kê và xử lý sự kiện
Tài liệu và mã nguồn:
- GroundingDINO – GitHub chính thức.
- Grounded SAM – GitHub.
Nếu bạn đang định tích hợp GroundingDINO vào camera_ai_project, tôi có thể hướng dẫn cách cài đặt, chạy thử trên ảnh và tích hợp với pipeline camera hiện tại bằng Python.

**Kiến trúc**
```bash
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                           INPUT – ĐẦU VÀO                                                                    │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘

                  IMAGE INPUT                                             TEXT INPUT
              [B x 3 x H x W]                                         "person . helmet . car ."
                    │                                                           │
                    │                                                           │
                    ▼                                                           ▼
┌─────────────────────────────────────────────────────┐  ┌─────────────────────────────────────────────────────┐
│              1. IMAGE BACKBONE                      │  │               2. TEXT BACKBONE                     │
│                                                     │  │                                                     │
│          SWIN TRANSFORMER (Swin-T)                  │  │                    BERT                             │
│                                                     │  │                                                     │
│  ┌───────────────────────────────────────────────┐  │  │  ┌───────────────────────────────────────────────┐  │
│  │ [Input Image]                                 │  │  │  │ [Text Input]                                 │  │
│  │       │                                       │  │  │  │       │                                       │  │
│  │       ▼                                       │  │  │  │       ▼                                       │  │
│  │ [Patch Embedding]                             │  │  │  │ [Tokenizer]                                  │  │
│  │       │                                       │  │  │  │       │                                       │  │
│  │       ▼                                       │  │  │  │       ▼                                       │  │
│  │ [Stage 1 - Swin Blocks]                       │  │  │  │ [Token IDs]                                  │  │
│  │       │                                       │  │  │  │       │                                       │  │
│  │       ▼                                       │  │  │  │       ▼                                       │  │
│  │ [Patch Merging]                               │  │  │  │ [Token Embedding]                            │  │
│  │       │                                       │  │  │  │       │                                       │  │
│  │       ▼                                       │  │  │  │       ▼                                       │  │
│  │ [Stage 2 - Swin Blocks]                       │  │  │  │ [Position Embedding]                         │  │
│  │       │                                       │  │  │  │       │                                       │  │
│  │       ▼                                       │  │  │  │       ▼                                       │  │
│  │ [Patch Merging]                               │  │  │  │ [BERT Transformer Encoder]                   │  │
│  │       │                                       │  │  │  │       │                                       │  │
│  │       ▼                                       │  │  │  │       ▼                                       │  │
│  │ [Stage 3 - Swin Blocks]                       │  │  │  │ [Token Features]                             │  │
│  │       │                                       │  │  │  │       │                                       │  │
│  │       ▼                                       │  │  │  │       ▼                                       │  │
│  │ [Patch Merging]                               │  │  │  │ [Text Projection]                            │  │
│  │       │                                       │  │  │  │                                               │  │
│  │       ▼                                       │  │  │  └───────────────────────────────────────────────┘  │
│  │ [Stage 4 - Swin Blocks]                       │  │  │                         │                           │
│  │       │                                       │  │  │                         ▼                           │
│  │       ▼                                       │  │  │                  TEXT FEATURES                      │
│  │ [Multi-Scale Feature Extraction]              │  │  │                    [B x T x D]                      │
│  └───────────────────────────────────────────────┘  │  └─────────────────────────────────────────────────────┘
│                                                     │
│                    │                                │
│                    ▼                                │
│          IMAGE FEATURES                             │
│       P3 / P4 / P5 (Ví dụ)                         │
│                                                     │
│    [B x C1 x H1 x W1]                              │
│    [B x C2 x H2 x W2]                              │
│    [B x C3 x H3 x W3]                              │
└───────────────────────────┬─────────────────────────┘
                            │
                            │
                            │                                      TEXT FEATURES
                            │                                      [B x T x D]
                            │                                           │
                            │                                           │
                            └───────────────────┬───────────────────────┘
                                                │
                                                ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                      3. FEATURE ENHANCER                                                                     │
│                               HỢP NHẤT ĐẶC TRƯNG ẢNH + VĂN BẢN                                                              │
│                                                                                                                              │
│   IMAGE FEATURES                                             TEXT FEATURES                                                   │
│       │                                                           │                                                          │
│       ▼                                                           ▼                                                          │
│   [Flatten Multi-Scale Features]                           [Text Token Features]                                             │
│       │                                                           │                                                          │
│       ▼                                                           ▼                                                          │
│   [Image Positional Encoding]                              [Text Positional Encoding]                                         │
│       │                                                           │                                                          │
│       ▼                                                           ▼                                                          │
│   ┌─────────────────────────────┐                         ┌─────────────────────────────┐                                    │
│   │ IMAGE SELF-ATTENTION        │                         │ TEXT SELF-ATTENTION         │                                    │
│   │                             │                         │                             │                                    │
│   │ Multi-Scale Deformable      │                         │ BERT-style Self-Attention   │                                    │
│   │ Self-Attention              │                         │                             │                                    │
│   │       │                     │                         │       │                     │                                    │
│   │       ▼                     │                         │       ▼                     │                                    │
│   │ Feed Forward Network        │                         │ Feed Forward Network        │                                    │
│   └──────────────┬──────────────┘                         └──────────────┬──────────────┘                                    │
│                  │                                                       │                                                   │
│                  └──────────────────────┬────────────────────────────────┘                                                   │
│                                         │                                                                                    │
│                                         ▼                                                                                    │
│                             ┌─────────────────────────┐                                                                      │
│                             │     BI-DIRECTIONAL      │                                                                      │
│                             │     CROSS ATTENTION     │                                                                      │
│                             │                         │                                                                      │
│                             │  IMAGE <----> TEXT      │                                                                      │
│                             │                         │                                                                      │
│                             │  Image-to-Text          │                                                                      │
│                             │  Text-to-Image          │                                                                      │
│                             └────────────┬────────────┘                                                                      │
│                                          │                                                                                   │
│                                          ▼                                                                                   │
│                               [ENHANCED FEATURES]                                                                            │
│                                                                                                                              │
│                      Enhanced Image + Enhanced Text                                                                         │
└──────────────────────────────────────────┬───────────────────────────────────────────────────────────────────────────────────┘
                                           │
                                           │
                                           ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                               4. LANGUAGE-GUIDED QUERY SELECTION                                                             │
│                                                                                                                              │
│     ENHANCED IMAGE FEATURES                         ENHANCED TEXT FEATURES                                                    │
│             │                                               │                                                                │
│             ▼                                               ▼                                                                │
│       [Image Tokens]                                  [Text Tokens]                                                         │
│          [N x D]                                        [T x D]                                                             │
│             │                                               │                                                                │
│             │                                               │                                                                │
│             └──────────────────────┬────────────────────────┘                                                                │
│                                    │                                                                                         │
│                                    ▼                                                                                         │
│                         [IMAGE-TEXT SIMILARITY]                                                                               │
│                                    │                                                                                         │
│                                    ▼                                                                                         │
│                          [SIMILARITY MATRIX]                                                                                 │
│                               [N x T]                                                                                        │
│                                    │                                                                                         │
│                                    ▼                                                                                         │
│                      [MAX SCORE PER IMAGE TOKEN]                                                                             │
│                                    │                                                                                         │
│                                    ▼                                                                                         │
│                            [TOP-K SELECTION]                                                                                 │
│                                    │                                                                                         │
│                                    ▼                                                                                         │
│                          [SELECTED IMAGE TOKENS]                                                                            │
│                                    │                                                                                         │
│                                    ▼                                                                                         │
│                            [OBJECT QUERIES]                                                                                  │
│                              [B x K x D]                                                                                    │
│                                                                                                                              │
│                (Ví dụ K = 900 trong cấu hình phổ biến)                                                                       │
└──────────────────────────────────────────┬───────────────────────────────────────────────────────────────────────────────────┘
                                           │
                                           │
                                           ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    5. CROSS-MODALITY DECODER                                                                 │
│                                                                                                                              │
│  INPUT: OBJECT QUERIES + ENHANCED IMAGE FEATURES + ENHANCED TEXT FEATURES                                                    │
│                                                                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐  │
│  │ DECODER LAYER 1                                                                                                        │  │
│  │                                                                                                                        │  │
│  │  [Object Queries]                                                                                                      │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Self-Attention]  <----- Các Object Queries trao đổi thông tin với nhau                                               │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Image Cross-Attention] <----- Truy xuất thông tin từ Image Features                                                  │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Text Cross-Attention]  <----- Truy xuất thông tin từ Text Features                                                   │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Feed Forward Network]                                                                                                │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Box Refinement]                                                                                                      │  │
│  └────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────────┘  │
│           │                                                                                                                  │
│           ▼                                                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐  │
│  │ DECODER LAYER 2                                                                                                        │  │
│  │                                                                                                                        │  │
│  │  [Self-Attention]                                                                                                      │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Image Cross-Attention]                                                                                               │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Text Cross-Attention]                                                                                                │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Feed Forward Network]                                                                                                │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Box Refinement]                                                                                                      │  │
│  └────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────────┘  │
│           │                                                                                                                  │
│           ▼                                                                                                                  │
│                        ...                                                                                                   │
│           │                                                                                                                  │
│           ▼                                                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐  │
│  │ DECODER LAYER 6                                                                                                        │  │
│  │                                                                                                                        │  │
│  │  [Self-Attention]                                                                                                      │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Image Cross-Attention]                                                                                               │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Text Cross-Attention]                                                                                                │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Feed Forward Network]                                                                                                │  │
│  │        │                                                                                                               │  │
│  │        ▼                                                                                                               │  │
│  │  [Final Box Refinement]                                                                                                │  │
│  └────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────────┘  │
│           │                                                                                                                  │
│           ▼                                                                                                                  │
│      [FINAL OBJECT QUERIES]                                                                                                  │
│           [B x K x D]                                                                                                       │
└──────────────────────────────────────────┬───────────────────────────────────────────────────────────────────────────────────┘
                                           │
                                           │
                                           ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                      6. PREDICTION HEAD                                                                      │
│                                                                                                                              │
│                                      [FINAL OBJECT QUERIES]                                                                  │
│                                               │                                                                              │
│                            ┌──────────────────┴──────────────────┐                                                           │
│                            │                                     │                                                           │
│                            ▼                                     ▼                                                           │
│                    BOX REGRESSION                       CONTRASTIVE CLASSIFICATION                                          │
│                            │                                     │                                                           │
│                            ▼                                     ▼                                                           │
│                       [MLP HEAD]                        [QUERY-TEXT SIMILARITY]                                              │
│                            │                                     │                                                           │
│                            ▼                                     ▼                                                           │
│                   [cx, cy, w, h]                        [K x T SCORES]                                                       │
│                            │                                     │                                                           │
│                            │                         So sánh với từng token văn bản                                          │
│                            │                                     │                                                           │
│                            └──────────────────┬──────────────────┘                                                           │
│                                               │                                                                              │
│                                               ▼                                                                              │
│                                      [PREDICTION OUTPUT]                                                                     │
└──────────────────────────────────────────┬───────────────────────────────────────────────────────────────────────────────────┘
                                           │
                                           │
                                           ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                         7. POST-PROCESSING                                                                  │
│                                                                                                                              │
│                     [Bounding Boxes]             [Text Similarity Scores]                                                    │
│                            │                               │                                                                 │
│                            ▼                               ▼                                                                 │
│                     [Box Threshold]                 [Text Threshold]                                                        │
│                            │                               │                                                                 │
│                            └──────────────┬────────────────┘                                                                 │
│                                           │                                                                                  │
│                                           ▼                                                                                  │
│                               [FILTER VALID PREDICTIONS]                                                                     │
│                                           │                                                                                  │
│                                           ▼                                                                                  │
│                                [RESCALE BOX COORDINATES]                                                                     │
│                                  Về kích thước ảnh gốc                                                                      │
│                                           │                                                                                  │
│                                           ▼                                                                                  │
│                                     FINAL OUTPUT                                                                             │
│                                                                                                                              │
│                     ┌─────────────────────────────────────────────────────┐                                                  │
│                     │                                                     │                                                  │
│                     │  Bounding Box                                      │                                                  │
│                     │  Label: person / helmet / car                      │                                                  │
│                     │  Confidence / Similarity Score                     │                                                  │
│                     │                                                     │                                                  │
│                     └─────────────────────────────────────────────────────┘                                                  │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```