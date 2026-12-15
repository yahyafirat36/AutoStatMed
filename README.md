# AutoStatMed

Klinik veri dosyası (CSV veya Excel) yükleyip otomatik istatistiksel analiz yapan bir web uygulaması. Normallik testi, iki grup karşılaştırması, korelasyon, ki-kare, ANOVA, sağkalım analizi, tekrarlayan ölçümler ve eğilim skoru gibi analizleri çalıştırır ve sonuçları akademik bir metin olarak özetler.

## Yapı

- `backend/`: FastAPI ile yazılmış analiz servisi (`api.py`, `StatEngine.py`)
- `frontend/`: React + Vite arayüzü

## Çalıştırma

### Backend

```bash
cd backend
python -m venv venv
# Windows: .\venv\Scripts\Activate.ps1
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn api:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Arayüz, analiz için `http://127.0.0.1:8000/analyze` adresine istek gönderir, bu yüzden önce backend'i başlatın.

## Beklenen sütunlar

Analizler sütun adlarına göre çalışır: `Yas`, `Cinsiyet`, `Kan_Basinci`, `Kan_Grubu`, `Iyilesme_Durumu`, `Takip_Suresi`, `Son_Durum`, `Ameliyat_Oncesi`, `Ameliyat_Sonrasi`, `Tedavi_Grubu`, `Kolesterol`. Eksik sütunlara ait analizler atlanır.
