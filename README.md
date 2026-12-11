# Smart Hebrew RTL

**A free Chrome extension that fixes Hebrew right-to-left (RTL) text in AI chats, without breaking the page layout.**

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/mceaejlgpljlmfmejpgfjmpolkehippf?utm_source=github) · [Website](https://seithx.github.io/smarthebrewrtl-extension-landing/) · [Privacy policy](https://seithx.github.io/smarthebrewrtl-extension-landing/privacy.html)

![Smart Hebrew RTL: Hebrew text shown right-to-left in an AI chat](og-image.png)

תוסף חינמי לכרום שמסדר כיוון טקסט בעברית (מימין לשמאל) בצ'אטים של בינה מלאכותית, בלי לשבור את הממשק.

## What it fixes

AI chat sites are built left-to-right. When you write or read Hebrew there, punctuation jumps to the wrong side, mixed Hebrew and English lines come out scrambled, and lists and quotes line up on the left. Smart Hebrew RTL sets the right direction for each block of text, and leaves the rest of the site as it is.

## Works on

- ChatGPT (including Deep Research reports)
- Claude (including Artifacts)
- Google AI Studio
- NotebookLM
- Lovable
- Base44
- Monday.com

## Features

- **UI-safe mode:** only the text you write and read changes direction. Sidebars, menus and buttons stay intact.
- **Code stays left-to-right:** code blocks and syntax highlighting keep their direction inside Hebrew conversations.
- **Typing in the chat box:** Hebrew you type in the ChatGPT and Claude composers aligns right, even on lines that start with English.
- **Live streaming:** answers are fixed as they stream in.
- **Native keyboard control:** Ctrl+Shift switches direction, as in Windows.
- **Per-site toggle:** turn it on or off for each site.
- **Private:** no analytics, no data collection. Everything runs on your device.

## About this repository

This repository holds the extension's website, served with GitHub Pages at <https://seithx.github.io/smarthebrewrtl-extension-landing/>.

| File | What it is |
| --- | --- |
| `index.html` | The landing page |
| `privacy.html` | The privacy policy |
| `sitemap.xml`, `robots.txt` | For search engines |
| `og-image.png` | The preview image used when the page is shared |
| `check-selectors.js` | A manual check that the supported sites' page selectors still exist |

## Author

Built by [Asaf Lecht](https://github.com/Seithx) (אסף לכט). Questions and feedback: open an issue in this repository.
