# Django Muhasebe Yönetim Sistemi

Bu proje, işletmelerin gelir-gider yönetimini kolaylaştırmak için geliştirilmiş bir **Muhasebe Yönetim Sistemi**dir. 
Sistem, kullanıcı dostu arayüzü ve SQLite veritabanı ile finansal işlemleri takip etmeyi kolaylaştırır.

## 🚀 Özellikler

- **Ana Sayfa**
  - 📈 Toplam Aylık Gelir
  - 💰 Bekleyen & Ödenmesi Gereken Faturalar
  - 👥 En Son Eklenen Müşteriler
  - 📊 Aylık Gider Grafiği

- **Fatura Yönetimi**
  - ⏳ Son ödeme tarihi 3 günden az kalan faturaların listelenmesi
  - 💳 Ödenmesi gereken toplam tutarların gösterilmesi

- **Müşteri Yönetimi**
  - 📂 Müşteri bilgilerini ekleme, düzenleme ve listeleme

- **Raporlama Sayfası**
  - 📊 Aylık gelirleri aylara göre filtreleme
  - 💼 Aylık kâr hesaplama ve analiz

- **Ayarlar Sayfası**
  - ⚙️ Kullanıcı yönetimi ve sistem yapılandırmaları

## 🛠 Kullanılan Teknolojiler

- **Backend:** Django (Python)
- **Veritabanı:** SQLite
- **Frontend:** Django Template Engine (HTML, CSS, Bootstrap)

## 📥 Kurulum

Projeyi kendi bilgisayarınıza kurmak için aşağıdaki adımları izleyin:

### Depoyu Klonlayın

```sh
git clone https://github.com/kullanici_adiniz/muhasebe-yonetim-sistemi.git
cd muhasebe-yonetim-sistemi
```


### Veritabanını Oluşturun ve Migrasyonları Uygulayın

```sh
python manage.py migrate
```

### Yönetici Hesabı Oluşturun

```sh
python manage.py createsuperuser
```

### Uygulamayı Çalıştırın

```sh
python manage.py runserver
```
Proje Görselleri
![1742592097212 (1)](https://github.com/user-attachments/assets/04d8a321-ee7f-4049-afc0-42d94e651228)
![1742592096561](https://github.com/user-attachments/assets/c085a641-5ebc-4a10-9802-28e107cfa5a1)
![1742592096709](https://github.com/user-attachments/assets/abaeea31-b575-4bc4-a59d-fe4d2aa7aa93)
![1742592096568](https://github.com/user-attachments/assets/abb3ec8e-b377-46f4-8b97-cdbcf8226830)
![1742592096682](https://github.com/user-attachments/assets/70174d5e-8c9f-4ba2-9c8c-d7fb19c14b77)


Tarayıcınızda **http://127.0.0.1:8000/** adresine giderek uygulamayı kullanabilirsiniz.
