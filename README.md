# Deteksi Objek dengan YOLOv8 Nano + Streamlit

Demo Pertemuan 6 (Deployment): aplikasi web untuk mendeteksi objek pada gambar
menggunakan model **YOLOv8 Nano pretrained** — langsung pakai, **tanpa training**.

Model `yolov8n.pt` sudah dilatih pada dataset COCO dan mengenali 80 jenis objek
(orang, mobil, kucing, botol, HP, kursi, dll). File model (~6 MB) otomatis
diunduh saat aplikasi pertama kali dijalankan, jadi tidak perlu disimpan di repo.

## Alur aplikasi

1. **Muat model** — `YOLO("yolov8n.pt")` dibungkus `@st.cache_resource`
2. **Pengaturan** — slider confidence & IoU, filter kelas (sidebar)
3. **Input** — upload gambar (`st.file_uploader`) atau foto (`st.camera_input`)
4. **Prediksi** — `model.predict(...)` (resize & normalisasi diurus YOLO)
5. **Tampilkan hasil** — gambar dengan bounding box + tabel objek

## Menjalankan di laptop

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Buka http://localhost:8501 di browser.

## Deploy ke Streamlit Cloud

1. Push repo ini ke GitHub (`git add . && git commit -m "..." && git push`)
2. Buka https://share.streamlit.io → **Create app**
3. Pilih repo, branch `main`, dan main file `app.py` → **Deploy**

> Catatan: `ultralytics` otomatis memasang `opencv-python`, yang butuh library
> sistem `libGL`. Server Streamlit Cloud tidak punya library itu, sehingga muncul
> `ImportError` saat `import cv2`. Solusinya file **`packages.txt`** (paket apt
> yang dipasang Streamlit Cloud) berisi `libgl1` dan `libglib2.0-0`.

## Checklist sebelum demo

- [ ] `streamlit run app.py` jalan tanpa error di laptop
- [ ] `git status` bersih, commit terakhir sudah ada di GitHub
- [ ] `requirements.txt` lengkap
- [ ] Link aplikasi bisa dibuka dari HP
