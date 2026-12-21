# 🙈 haze-redact

[🇹🇷 Türkçe](docs/README.tr.md)

Hides passwords, codes and card numbers in a text.

> 🚧 **In progress: there is no code here yet.** A first version already runs in our own setup; we are turning it into
> something you can install.

## Is it for you?

- You send customer messages or support tickets to an AI model
- You share logs or screenshots of text with a colleague
- You store chat history and do not want card numbers in it

## What it will look like

```text
Your code is 481 920, the card ends the 4th.
Your code is [hidden], the card ends the 4th.
```

This is how it looks in our own assistant today, with a made-up password. The value opens only on the card; pasted back
into the chat, it is hidden before the model sees it. The screen is not part of this project.

![A chat in Turkish: a card shows a made-up password, and the same password sent as a message appears as a hidden marker](docs/images/hidden-in-chat.png)

## How it will behave

- Understands Turkish and English, also when a value is split over several lines.
- Leaves ordinary sentences and amounts alone.
- Works on your own computer and keeps no copy of what it hid.

Built with: Python

The code and an installation guide will arrive together. Have a case it should cover? Open an issue, in
English or Turkish.

## License

[Apache License 2.0](LICENSE)

More projects and videos: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
