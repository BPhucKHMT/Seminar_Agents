# Giới thiệu Dataset và Hướng dẫn sử dụng

## 1. Giới thiệu Data (Dataset)

Dataset cung cấp trong thư mục này được lưu trữ trong tệp **`retrieval_data.csv`**. Đây là một tập dữ liệu phục vụ cho bài toán Truy xuất Thông tin (Information Retrieval - IR) và Hỏi đáp (Question Answering) trên văn bản tiếng Việt, tập trung vào lĩnh vực pháp luật và thủ tục hành chính.

### Cấu trúc dữ liệu
Tệp `retrieval_data.csv` gồm có 2 cột chính:
- **`question`**: Các câu hỏi bằng tiếng Việt xoay quanh các chủ đề luật, nghị định, hoặc các thủ tục hành chính (ví dụ: "Phó Tổng Giám đốc Ngân hàng Chính sách xã hội được xếp lương theo bảng lương như thế nào?").
- **`document`**: Văn bản/Đoạn văn bản pháp luật chứa thông tin trả lời tương ứng cho câu hỏi.

Dataset này rất hữu ích để thử nghiệm các hệ thống tìm kiếm (Search Engines), truy xuất tài liệu (Document Retrieval) và Retrieval-Augmented Generation (RAG).

---

## 2. Hướng dẫn sử dụng

Để có thể bắt đầu sử dụng dataset cũng như chạy các thử nghiệm trong file `Demo.ipynb`, bạn cần thực hiện theo các bước sau:

### Bước 1: Khởi tạo môi trường và cài đặt thư viện
Bạn nên sử dụng môi trường ảo (Virtual Environment) hoặc Google Colab. Các thư viện chính cần sử dụng bao gồm `pandas` (để đọc dữ liệu), `rank_bm25` (thuật toán tìm kiếm theo từ khóa) và `sentence-transformers` (tìm kiếm ngữ nghĩa - semantic search).

Chạy lệnh sau trong Terminal để cài đặt các thư viện cần thiết:
```bash
pip install pandas numpy torch transformers sentence-transformers rank_bm25 sentencepiece protobuf
```

### Bước 2: Đọc dữ liệu

Bạn có thể tải dữ liệu lên dễ dàng thông qua thư viện `pandas` trong Python:

```python
import pandas as pd

# Đọc file dữ liệu
df = pd.read_csv('retrieval_data.csv')

# Xem một số dòng dữ liệu đầu tiên
print(df.head())
```

### Bước 3: Chạy thử nghiệm với `Demo.ipynb`
Trong thư mục này, đã có sẵn file Notebook **`Demo.ipynb`**. File này minh họa cụ thể cách hoạt động của một hệ thống truy xuất tài liệu:
1. Mở file `Demo.ipynb` bằng Jupyter Notebook, Jupyter Lab hoặc VS Code.
2. Code trong notebook sẽ minh họa cách:
   - Làm sạch và tiền xử lý văn bản tiếng Việt.
   - Sử dụng **BM25** để tìm kiếm theo từ khóa (Lexical Search).
   - Sử dụng mô hình **Sentence-Transformers** (hoặc các mô hình NLP tiếng Việt khác) để tìm kiếm theo ngữ nghĩa (Semantic Search).
3. Chạy từng ô code (Cell) để tự mình đánh giá kết quả trực quan.
