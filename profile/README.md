<p align="center">
  <img src="wiqa.svg" width="72" height="72" alt="Wiqa">
</p>

<h1 align="center">وِقاء · Wiqa</h1>

<p align="center">
  <b>Open-source security that runs inside your app, not in front of it.</b><br>
  It sees the exact query, command, path or address your code is about to use, stops the attack before it runs, and explains what happened in Arabic and English.
</p>

<p align="center">
  <a href="https://wiqa.shift-agency.net/">Website</a> ·
  <a href="https://pypi.org/project/wiqa/">PyPI</a> ·
  <a href="https://www.npmjs.com/package/wiqa">npm</a> ·
  <a href="https://packagist.org/packages/wiqa/wiqa">Packagist</a> ·
  <a href="https://wiqa.shift-agency.net/vulnerabilities.html">What it stops</a> ·
  <a href="https://wiqa.shift-agency.net/security.html">Report a flaw</a>
</p>

---

## Start in two lines

```bash
pip install wiqa      # Python 3.10+: FastAPI, Flask, Django
npm install wiqa      # Node.js 20+: Express, Fastify, Koa, Hono, NestJS, Next.js
composer require wiqa/wiqa   # PHP 8.2+: Laravel, Symfony, Slim, WordPress, plain PHP
```

Start in monitor mode: Wiqa logs what it would have stopped and blocks nothing until you switch blocking on.

## What it stops

| Group | Attacks |
|---|---|
| Injection | SQL and NoSQL (MongoDB) injection, shell commands, path traversal, XSS, ReDoS, second-order injection |
| Access | IDOR, brute force on login, CSRF, mass assignment, open redirect |
| Server | SSRF, malicious uploads (judged by the file's real content, not its name) |

Python and Node run the same Rust engine, so they give the same answer for the same input. The PHP library follows the same rules, written in PHP, so there is no extension to install. What each one does not cover is listed in its README.

Every finding says what happened, where, and how to fix it in your code.

## Repositories

| Repo | What it is |
|---|---|
| [wiqa-python](https://github.com/wiqa-dev/wiqa-python) | The Python library |
| [wiqa-node](https://github.com/wiqa-dev/wiqa-node) | The Node.js library |
| [wiqa-php](https://github.com/wiqa-dev/wiqa-php) | The PHP library |
| [wiqa-engine](https://github.com/wiqa-dev/wiqa-engine) | The detection engine in Rust, built to WebAssembly and to a native library |

---

<div dir="rtl">

## بالعربي

**وِقاء** مكتبة حماية مجانية ومفتوحة المصدر، بتشتغل جوه تطبيقك مش قدّامه. بتشوف الأمر اللي الكود بتاعك هيبعته للداتابيز أو للسيرفر بالظبط، وبتوقف الهجمة قبل ما تتنفذ، وبتقولك بالعربي إيه اللي حصل وإزاي تقفل الثغرة في الكود.

ابدأ بوضع المراقبة: وِقاء بتسجّل اللي كانت هتوقفه من غير ما توقف حاجة، ولما تطمن شغّل الحماية.

لقيت ثغرة في وِقاء نفسها؟ بلّغنا من [صفحة الإبلاغ](https://wiqa.shift-agency.net/security.html)، من غير ما تفتح issue عام.

</div>
