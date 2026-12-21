# 🙈 haze-redact

[🇹🇷 Türkçe](docs/README.tr.md)

**Hides passwords, codes and card numbers in a text before you share it with an AI or anyone else.**

You paste an email, a log or a chat into ChatGPT and notice too late that there was a password in it. This hides such values first and leaves the rest readable.

> 🚧 **In progress: there is no code here yet.** A first version runs in my own home; I am turning it into something you
> can install.

## Is it for you?

- You send customer messages or support tickets to an AI model
- You share logs or screenshots of text with a colleague
- You store chat history and do not want card numbers in it

## What it will look like

```text
Your code is 481 920, the card ends the 4th.
Your code is [hidden], the card ends the 4th.
```

## How it will behave

- Understands Turkish and English, also when a value is split over several lines.
- Leaves ordinary sentences and amounts alone.
- Works on your own computer and keeps no copy of what it hid.

Built with: Python

The code, its license and an installation guide will arrive together. Have a case it should cover? Open an issue, in
English or Turkish.

More projects and videos: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
