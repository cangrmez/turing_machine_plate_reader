# turing_machine_plate_reader
# Turing Makinesi ile Araç Plaka Formatı Tanıyıcı

Özdevinimler Kuramı (Automata Theory) Final Projesi 2

Bu proje, **NNLLNNN** formatındaki araç plakalarını **Turing Makinesi** modeli kullanarak kabul veya red eden bir simülatördür.

---

## 📋 Proje Amacı

Gerçek hayatta kullanılan plaka doğrulama sistemlerini Turing Makinesi kavramlarıyla modellemek.  
Tüm kontroller **durum geçişleri** ile yapılmıştır (if-else kullanılmamıştır).

---

## 🎯 Tanınan Dil (Format)

- **Format:** `NNLLNNN`
- **N** → Rakam (0-9)
- **L** → Büyük Harf (A-Z)
- **Toplam Uzunluk:** Tam 7 karakter

**Geçerli Örnekler:**
- `55AB123`
- `34TR456`
- `06AA789`

**Geçersiz Örnekler:**
- `55ab123` (küçük harf)
- `5AB123` (eksik karakter)
- `AB34123` (yanlış sırada harf)
- `555AB12` (fazla karakter)

---

## ✨ Özellikler

- Tamamen **durum tabanlı** Turing Makinesi simülasyonu
- Adım adım bant ve kafa hareketi gösterimi
- Detaylı geçiş tablosu
- Kabul (`q7`) ve Red (`q_reject`) durum yönetimi
- Kullanıcı dostu arayüz
- Hata toleransı (küçük harf, yanlış uzunluk, yanlış format)
