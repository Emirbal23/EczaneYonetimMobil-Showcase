# Eczane Yonetim Mobil Uygulamasi

React Native ve TypeScript ile gelistirilmis, eczane operasyonlari ve musteri ilac takibi icin tasarlanmis mobil uygulama projesidir. Proje, Bilgisayar Muhendisligi bitirme projesi kapsaminda gercek eczane senaryolarina gore modellenmistir.

> Kaynak kod, fikri mulkiyet ve guvenlik nedeniyle private tutulmaktadir. Teknik inceleme veya is gorusmesi sureci icin istek uzerine erisim saglanabilir.

## Proje Ozeti

Eczane Yonetim Mobil Uygulamasi iki ana kullanici rolune odaklanir:

- **Eczaci:** stok, ilac katalogu, calisanlar, rezervasyonlar, finans hareketleri ve eczane profili yonetimi
- **Musteri:** ilac takibi, doz hatirlaticilari, randevu/rezervasyon olusturma ve konuma gore eczane arama

Uygulama sadece statik ekranlardan olusmaz; mobil arayuz, Node.js tabanli backend ve PostgreSQL veri modeli ile uctan uca urun akisini gosterecek sekilde tasarlanmistir.

## One Cikan Ozellikler

- Rol bazli giris ve navigasyon
- Eczaci paneli ve operasyon ozeti
- Stok ve ilac katalog yonetimi
- Musteri ilac dolabi ve aktif tedavi takibi
- Doz zamanlama ve lokal bildirim hatirlaticilari
- Randevu ve teslim alma rezervasyonu akislari
- Konuma gore eczane listeleme
- Eczaneler arasi tedarik/ilan senaryolari
- PostgreSQL destekli backend veri modeli
- Token tabanli kimlik dogrulama ve rol bazli yetkilendirme

## Teknoloji Yigini

| Alan | Teknolojiler |
| --- | --- |
| Mobil | React Native, TypeScript |
| State & Navigation | Redux Toolkit, React Navigation, AsyncStorage |
| Bildirimler | Notifee |
| Backend | Node.js, TypeScript, REST API |
| Veritabani | PostgreSQL |
| Diger | Konum servisleri, rol bazli erisim, token auth |

## Mimari Yaklasim

Mobil uygulama, eczaci ve musteri akislari icin ayrilmis ekranlar, tekrar kullanilabilir bilesenler ve rol bazli navigasyon yapisi uzerine kuruludur. Backend tarafinda REST API, PostgreSQL tablolari ve token tabanli auth mekanizmasi bulunur.

Bu yapi projenin yalnizca bir arayuz prototipi olmadigini; veri destekli ekranlar, is akislari ve gercek kullanici senaryolari uzerinden tasarlandigini gosterir.

## Gosterdigi Yetkinlikler

- React Native ile mobil uygulama gelistirme
- TypeScript ile daha guvenli frontend/backend kod yapisi
- Rol bazli UX ve navigasyon tasarimi
- API entegrasyonu ve veri odakli ekranlar
- PostgreSQL veri modelleme
- Auth, bildirim, konum ve operasyonel is akisi tasarimi
- Bitirme projesini urun mantigiyla gelistirme

## Kaynak Kod Erisimi

Kaynak kod public olarak paylasilmamaktadir. Kod incelemesi gereken sirketler veya teknik gorusmeler icin GitHub uzerinden private repo erisimi verilebilir.

## Gelistirici

**Emirhan Bal**  
Computer Engineering Student | React Native Developer | TypeScript | Mobile & AI-Integrated Product Workflows

- GitHub: [github.com/Emirbal23](https://github.com/Emirbal23)
- LinkedIn: [linkedin.com/in/emirhan-bal-551239253](https://www.linkedin.com/in/emirhan-bal-551239253/)
