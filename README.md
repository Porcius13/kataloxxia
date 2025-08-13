# 🛍️ KATALOGGIA - E-Ticaret Ürün Takip Platformu

Modern e-ticaret sitelerinden ürün URL'lerini ekleyerek kişisel katalog oluşturabileceğiniz, fiyat takibi yapabileceğiniz ve koleksiyonlar paylaşabileceğiniz web uygulaması.

## ✨ Özellikler

### 🎯 Ana Özellikler
- **Akıllı Web Scraping**: 10+ e-ticaret sitesini otomatik kazıma
- **Kişisel Katalog**: Ürünlerinizi organize edin
- **Fiyat Takibi**: Fiyat değişimlerini izleyin
- **Koleksiyonlar**: Ürünlerinizi kategorilere ayırın
- **Paylaşım**: Koleksiyonlarınızı başkalarıyla paylaşın
- **Modern UI**: Glassmorphism tasarım, dark/light mode

### 🛒 Desteklenen E-ticaret Siteleri
- Zara
- H&M
- Mango
- U.S. Polo Assn
- New Balance
- LTB Jeans
- Ve daha fazlası...

## 🚀 Kurulum

### Gereksinimler
- Python 3.8+
- pip

### Adımlar
1. Repository'yi klonlayın:
```bash
git clone https://github.com/yourusername/kataloggia.git
cd kataloggia
```

2. Gerekli paketleri yükleyin:
```bash
pip install -r requirements.txt
```

3. Uygulamayı çalıştırın:
```bash
python app.py
```

4. Tarayıcınızda `http://localhost:5000` adresine gidin

## 🛠️ Teknolojiler

### Backend
- **Flask**: Web framework
- **SQLite**: Veritabanı
- **Playwright**: Web scraping
- **SQLAlchemy**: ORM

### Frontend
- **HTML5 + CSS3**: Modern web standartları
- **JavaScript**: Dinamik etkileşimler
- **Bootstrap**: Responsive tasarım
- **Glassmorphism**: Modern UI trendi

## 📁 Proje Yapısı

```
kataloggia/
├── app.py                 # Ana Flask uygulaması
├── models.py             # Veritabanı modelleri
├── scraper.py            # Web scraping fonksiyonları
├── requirements.txt      # Python bağımlılıkları
├── templates/            # HTML şablonları
│   ├── dashboard.html
│   ├── collections.html
│   └── ...
├── static/               # CSS, JS, resimler
└── README.md
```

## 🔧 Kullanım

1. **Kayıt Olun**: Yeni hesap oluşturun
2. **Ürün Ekleyin**: E-ticaret sitesinden ürün URL'sini yapıştırın
3. **Koleksiyon Oluşturun**: Ürünlerinizi kategorilere ayırın
4. **Takip Edin**: Fiyat değişimlerini izleyin
5. **Paylaşın**: Koleksiyonlarınızı başkalarıyla paylaşın

## 🌐 Canlı Demo

[Render Platform](https://kataloggia.onrender.com) üzerinde canlı demo

## 📝 Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

## 🤝 Katkıda Bulunma

1. Fork edin
2. Feature branch oluşturun (`git checkout -b feature/AmazingFeature`)
3. Commit edin (`git commit -m 'Add some AmazingFeature'`)
4. Push edin (`git push origin feature/AmazingFeature`)
5. Pull Request oluşturun

## 📞 İletişim

- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

---

⭐ Bu projeyi beğendiyseniz yıldız vermeyi unutmayın!
