# 🙈 haze-redact

[🇬🇧 English](../README.md)

Metindeki şifre, kod ve kart numaralarını gizler.

> 🚧 **Yapım aşamasında: burada henüz kod yok.** İlk hâli kendi sistemimizde çalışıyor, sizin de kurabileceğiniz bir
> araca dönüştürüyoruz.

## Kimin işine yarar?

- Müşteri mesajlarını ya da destek kayıtlarını yapay zekâ modeline gönderiyorsanız
- İş arkadaşınızla log ya da yazışma paylaşıyorsanız
- Sohbet geçmişi saklıyor, içinde kart numarası kalsın istemiyorsanız

## Nasıl görünecek

```text
Kodunuz 481 920, kartın süresi ayın 4'ünde doluyor.
Kodunuz [gizlendi], kartın süresi ayın 4'ünde doluyor.
```

Bugün kendi asistanımızda böyle görünüyor, şifre uydurma. Değer yalnızca kartta açılıyor; sohbete geri yapıştırılınca
modele gitmeden gizleniyor. Bu ekran projenin parçası değil.

![Sohbet ekranı: kartta uydurma bir şifre görünüyor, aynı şifre mesaj olarak gönderilince gizli işaretine dönüşüyor](images/hidden-in-chat.png)

## Nasıl davranacak

- Türkçe ve İngilizce anlar, değer birkaç satıra bölünse de bulur.
- Sıradan cümlelere ve tutarlara dokunmaz.
- Kendi bilgisayarınızda çalışır, gizlediğinin kopyasını tutmaz.

Kullanılan teknoloji: Python

Kod ve kurulum rehberi birlikte gelecek. Şu durumu da kapsasın dediğiniz bir şey varsa issue açın, Türkçe
olur.

## Lisans

[Apache License 2.0](../LICENSE)

Diğer projeler ve videolar: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
