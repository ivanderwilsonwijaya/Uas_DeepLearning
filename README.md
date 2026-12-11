# Chatbot Tanya Jawab Python (Fine-Tuning GPT-2)

Projek UAS Pembelajaran Mendalam, Informatika UAJY, Gasal 2026/2027.

## Anggota
| Nama | NPM | Tugas |
|---|---|---|
| Samuel Christovel Siahaan | 240712922 | Dataset dan tokenisasi |
| Ivander Wilson Wijaya | 240712930 | Fine-tuning model |
| Tri Jaya Aditya Sinaga | 240712995 | Prediksi dan evaluasi |
| Rapha Shalom Parapat | 240712999 | Aplikasi Streamlit dan deployment |

## Deskripsi
Chatbot berbahasa Indonesia untuk menjawab pertanyaan seputar Python.
Model GPT-2 small (124M) di-finetune dengan data tanya jawab, lalu
dipakai di aplikasi Streamlit.

## Dataset
`original_dataset.csv`, 5.648 baris percakapan. Diubah ke format
instruction, input, output, lalu dibagi 85% train, 5% validasi, 10% test.

## Isi Repository
- `original_dataset.csv`: dataset
- `Notebook_LLM_CHAT_Kelas_NamaKEL.ipynb`: fine-tuning dan evaluasi
- `MainStreamlit_Kelas_NamaKEL.py`: aplikasi chatbot
- `requirements.txt`: daftar library

## Cara Menjalankan
1. `pip install -r requirements.txt`
2. `streamlit run MainStreamlit_Kelas_NamaKEL.py`

## Link
- Aplikasi: (diisi setelah deploy)
- Model: (diisi setelah upload ke Hugging Face)

## Hasil
- Train/validation loss: (diisi)
- Rata-rata skor (0–5): (diisi)

## Keterbatasan
GPT-2 dilatih terutama dengan bahasa Inggris, sehingga jawaban bahasa
Indonesia bisa kurang tepat.
