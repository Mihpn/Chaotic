# 🔐 Chaotic Cryptography Project
Ứng dụng hệ hỗn loạn (Chaotic System) vào bảo mật dữ liệu và mã hóa ảnh.

## 📖 Overview
Đây là đồ án nghiên cứu ứng dụng các thuật toán hỗn loạn vào lĩnh vực mật mã học.
Mục tiêu chính là xây dựng mô hình mã hóa – giải mã dựa trên PRNG Chaotic,
đồng thời đánh giá mức độ bảo mật thông qua các phép đo thống kê.

Project tập trung vào:

- Chaotic PRNG
- Image Encryption / Decryption
- Salt & Diffusion
- Correlation Analysis
- Security Evaluation

## 🧠 Key Concepts
- Chaos Theory
- Cryptography
- Image Encryption
- Pseudo Random Number Generator (PRNG)
- Security Metrics

## 🧱 Project Structure

Chaos.ipynb # Mô phỏng hệ hỗn loạn
Encryption.ipynb # Thuật toán mã hóa
Decryption.ipynb # Thuật toán giải mã
DecSalt.ipynb # Xử lý salt
Danhgia.ipynb # Đánh giá bảo mật
PRNG-CS-FixSbox.ipynb # PRNG dựa trên chaotic system
correlation.py # Phân tích tương quan
resizeimage.ipynb # Xử lý ảnh đầu vào


## ⚙️ Technologies Used
- Python
- Jupyter Notebook
- NumPy
- OpenCV (image processing)
- Matplotlib

## 🔬 Methodology
1. Sinh số giả ngẫu nhiên từ hệ hỗn loạn.
2. Áp dụng diffusion và confusion cho dữ liệu ảnh.
3. Mã hóa và giải mã ảnh thử nghiệm.
4. Phân tích histogram, correlation và entropy để đánh giá bảo mật.

## 🚀 How to Run

Clone repository:

```bash
git clone https://github.com/Mihpn/Chaotic.git
cd Chaotic
Chạy theo thứ tự:

Chaos.ipynb

Encryption.ipynb

Decryption.ipynb

Danhgia.ipynb

📊 Results

Giảm correlation giữa các pixel

Phân bố histogram đồng đều

Tăng entropy của ảnh mã hóa

🎓 Academic Purpose

Project được thực hiện như một đồ án nghiên cứu về bảo mật dựa trên lý thuyết hỗn loạn.
