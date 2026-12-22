# Sakarya Büyükşehir Belediyesi Tanıtım Sayfası

React ile hazırlanmış bir tanıtım sitesi. Sakarya Büyükşehir Belediyesi Bilgi İşlem Dairesi Başkanlığı'nı, bağlı müdürlükleri ve belediyenin dijital projelerini tanıtır.

> **Bu proje kısa dönem staj çalışmasıdır.** Öğrenme amacıyla hazırlanmıştır, Sakarya Büyükşehir Belediyesi'nin resmî sitesi değildir.

![Ana sayfa](docs/ana-sayfa.jpg)

## Neler var?

- Bilgi İşlem'e bağlı müdürlüklerin ve dijital projelerin tanıtımı
- 7 soruluk bağımlılık farkındalık testi: puanı hesaplar, yüksek çıkarsa destek hattına yönlendirir
- Boş alan kontrolü yapan örnek iletişim formu

![Projeler](docs/projeler.jpg)

![Farkındalık testi](docs/farkindalik-testi.jpg)

## Bilinmesi gerekenler

- Ekip bölümündeki isimler örnektir, gerçek çalışanlar değildir.
- İletişim formu mesaj göndermez. Teste ve forma yazılan bilgiler kaydedilmez, tarayıcıdan dışarı çıkmaz.
- Farkındalık testi tıbbi bir değerlendirme değildir.

## Teknolojiler

React 19, React Router 7, Vite 8, CSS, Oxlint

## Çalıştırma

Node.js 22.12 veya üstü gerekir.

```bash
npm install
npm run dev
```

Sonra tarayıcıda `http://localhost:5173` adresini açın.

## Klasörler

```
src/components/   Sayfa bölümleri ve farkındalık testi
src/assets/       Görseller
src/App.jsx       Sayfa yönlendirmeleri
docs/             Ekran görüntüleri
```
