# YMH219 - Konuşma Uygulaması (Speech-to-Text / Text-to-Speech)

Nesne Tabanlı Programlama (YMH 219) dersi için yazılan metni Türkçe okuyan ve mikrofondan alınan konuşmayı metne çeviren Windows Forms uygulaması.

**Öğrenci:** Muhammed Metin Kızıl
**Öğrenci No:** 250541038

## Kullanılan Teknolojiler / NuGet Paketleri

- C# / .NET 8, Windows Forms
- Metinden sese: Windows `Windows.Media.SpeechSynthesis` (Türkçe ses)
- Sesten metne: [Vosk](https://alphacephei.com/vosk/) 0.3.38 (internetsiz tanıma)
- Mikrofon: NAudio 2.2.1

## Kurulum ve Çalıştırma

Gereksinim: 64 bit Windows 10/11, .NET 8 SDK (veya ".NET masaüstü geliştirme" yüklü Visual Studio 2022), Windows Türkçe konuşma sesi ve mikrofon. İlk derlemede NuGet paketleri için internet gerekir.

Türkçe konuşma tanıma modeli `model` klasöründe depoyla birlikte gelir; ayrıca indirmek gerekmez.

```bash
dotnet run
```

Başka bilgisayarda sorun çıkarsa:

- Türkçe ses bulunamadı uyarısı: Windows Ayarları > Saat ve dil > Konuşma bölümünden Türkçe sesi ekle.
- Konuşma tanıma açılmıyorsa: Microsoft Visual C++ Redistributable (x64) kurulu olmalıdır.

Mikrofon algılanmazsa: Windows Ayarları > Gizlilik ve güvenlik > Mikrofon bölümünden masaüstü uygulamalarının erişimine izin ver.

## Temel Özellikler

- Yazılan metni okutma; Başlat, Duraklat/Devam Et, Durdur ve Temizle
- Mikrofondan konuşmayı metne aktarma, konuşurken ara sonucu gösterme
- Etkin işlemi gösteren durum çubuğu ve mikrofon ses seviyesi göstergesi
- Mikrofon sessizdeyse veya ses gelmiyorsa uyarı
- Mikrofon, ses veya model bulunamadığında anlaşılır hata mesajı

## Sınıf Yapısı

| Sınıf | Görevi |
|---|---|
| `TextToSpeechService` | Metni sese çevirme, duraklatma, durdurma |
| `SpeechToTextService` | Mikrofon kaydı ve konuşma tanıma |
| `SpeechForm` | Arayüz |

## Ekran Görüntüleri

**Metin okunurken**

![Metin okunurken](screenshots/metinden-sese.png)

**Mikrofon dinlenirken**

![Mikrofon dinlenirken](screenshots/sesten-metne.png)

## Bilinen Sınırlamalar

- Küçük Türkçe model her kelimeyi doğru tanıyamaz; noktalama ve büyük harf üretmez.
- Konuşma modeli: [Vosk](https://alphacephei.com/vosk/models) `vosk-model-small-tr-0.3`; lisans bilgisi model sayfasındadır.
- Okuma ve dinleme aynı anda yapılamaz.
