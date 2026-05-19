# S-DES Data Security Project

Bu proje, **S-DES (Simplified Data Encryption Standard)** algoritmasının eğitim amaçlı Python uygulamasını içerir. Projede S-DES çekirdek algoritması, Streamlit tabanlı etkileşimli web arayüzü, doğrulama testleri, kaba kuvvet analizi ve diferansiyel kriptanaliz yardımcıları bulunmaktadır.

## İçerik

- S-DES anahtar üretimi (`K1`, `K2`)
- Tek blok şifreleme ve şifre çözme
- ECB, CBC ve OFB blok şifreleme kipleri
- Adım adım işlem izleri
- Bilinen açık metin ile kaba kuvvet anahtar arama
- S-kutusu fark dağılım tablosu ve diferansiyel analiz yardımcıları
- Streamlit ile etkileşimli web arayüzü
- Proje raporu ve sunum dosyaları

## Proje Yapısı

```text
.
├── Kod/
│   └── data_security/
│       └── kod/
│           ├── sdes_core.py
│           ├── sdes_web_interface.py
│           └── test_sdes_core.py
├── Rapor/
│   ├── SDES_Rapor_Grup1.docx
│   └── SDES_Rapor_Grup1.pdf
├── Sunum/
│   └── SDES_Sunum_Grup1.pdf
├── requirements.txt
└── README.md
```

## Kurulum

```bash
pip install -r requirements.txt
```

## Çalıştırma

Streamlit arayüzünü başlatmak için:

```bash
cd Kod/data_security/kod
streamlit run sdes_web_interface.py
```

Doğrulama testlerini çalıştırmak için:

```bash
cd Kod/data_security/kod
python test_sdes_core.py
```

## Test Vektörü

```text
Anahtar:       1010000010
Açık metin:    11010111
K1:            10100100
K2:            01000011
Şifreli metin: 10101000
```

## Not

S-DES eğitim amaçlı basitleştirilmiş bir algoritmadır. Gerçek dünyada hassas verileri korumak için kullanılmamalıdır.
