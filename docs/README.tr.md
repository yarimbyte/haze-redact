# 🙈 haze-redact

[🇬🇧 English](../README.md)

**Metindeki şifre, kod ve kart numaralarını yapay zekâyla ya da başkasıyla paylaşmadan önce gizler.**

Bir maili, logu ya da sohbeti ChatGPT'ye yapıştırıyorsunuz, içinde şifre olduğunu iş işten geçince fark ediyorsunuz. Bu araç önce o değerleri gizler, kalanı okunur bırakır.

> 🚧 **Yapım aşamasında: burada henüz kod yok.** İlk hâli kendi evimde çalışıyor, sizin de kurabileceğiniz bir şeye
> dönüştürüyorum.

## Kimin işine yarar?

- Müşteri mesajlarını ya da destek kayıtlarını yapay zekâ modeline gönderiyorsanız
- İş arkadaşınızla log ya da yazışma paylaşıyorsanız
- Sohbet geçmişi saklıyor, içinde kart numarası kalsın istemiyorsanız

## Nasıl görünecek

```text
Kodunuz 481 920, kartın süresi ayın 4'ünde doluyor.
Kodunuz [gizlendi], kartın süresi ayın 4'ünde doluyor.
```

## Nasıl davranacak

- Türkçe ve İngilizce anlar, değer birkaç satıra bölünse de bulur.
- Sıradan cümlelere ve tutarlara dokunmaz.
- Kendi bilgisayarınızda çalışır, gizlediğinin kopyasını tutmaz.

Kullanılan teknoloji: Python

Kod, lisansı ve kurulum rehberi birlikte gelecek. Şu durumu da kapsasın dediğiniz bir şey varsa issue açın, Türkçe
olur.

Diğer projeler ve videolar: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
