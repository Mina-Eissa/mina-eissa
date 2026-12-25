<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Mina Eissa, backend engineer. I build systems that stay correct when everyone clicks at once. Animation: two cashiers try to sell the last item; the stock row is locked, the first sale succeeds and the second is told it is sold out.">
</picture>

That race is a real case from [ONE](https://github.com/Mina-Eissa/portfolio/tree/main/ONE), a point of sale I built, and it has its own test.

I work in **Python/Django** and **PHP/Laravel**, from Egypt, and I'm **open to remote backend roles**.

**[Email me](mailto:minaeissa26@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/mina-eissa-5b71aa1aa/)**

## Featured: ONE, a point of sale for a retail chain

<a href="https://github.com/Mina-Eissa/portfolio/tree/main/ONE">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mina-Eissa/portfolio/main/ONE/images/21-dark-pos.png">
    <img src="https://raw.githubusercontent.com/Mina-Eissa/portfolio/main/ONE/images/03-pos-cart.png" width="100%" alt="ONE point of sale screen in Arabic: product grid on the right, a cart with a latte and drink notes on the left">
  </picture>
</a>

Built for a chain of about five branches selling packaged goods and drinks made on site. Arabic, right-to-left, on desktop and phone.

- **Stock can't go negative and the ledger can't be edited.** PostgreSQL triggers and functions enforce it, so no screen or API call can get around the rules.
- **Selling a latte consumes coffee, milk and a cup.** Recipes keep ingredient stock and profit real.
- **Approvals reach the manager's phone live**, through PostgreSQL `LISTEN/NOTIFY`, Redis and Django Channels.

`Django` `PostgreSQL` `Redis` `WebSockets` `React` `TypeScript` · **[See the screens and a 1-minute video](https://github.com/Mina-Eissa/portfolio/tree/main/ONE)**

## More things I've built

| Project | The interesting part | Built with |
|:--|:--|:--|
| **[Knowlix Lite](https://github.com/Mina-Eissa/Knowlix_Lite)**<br>Multi-tenant help center and ticketing API | Queries are scoped to their workspace by default. Webhooks use a transactional outbox, so a rolled-back action never fires one. | Laravel, MySQL |
| **[StudentTracker](https://github.com/Mina-Eissa/StudentTracker)**<br>Attendance and behavior tracking for teachers | An append-only event log, and grade history that is added to, never overwritten. | Django, PostgreSQL, Supabase |
| **[Soundy](https://github.com/Mina-Eissa/soundy)**<br>Music streaming API | Audio streaming, playlists, follows, reactions and comments. | Django, PostgreSQL |
| **[Waveform](https://github.com/Mina-Eissa/audio-compression-app)**<br>Audio compression studio | Compresses in the browser with FFmpeg.wasm, or on the server. | FastAPI, React, Supabase |

I also wrote a lossy **audio codec from scratch** in Python: MDCT, psychoacoustic model, bit allocation, Huffman coding, and the decoder to match.

## From contestant to coach

I competed in the Upper Egypt ECPC. Now I coach the next generation at the **ICPC Assiut Community** and for the **Egypt Olympiad in Informatics**, and teach as a virtual instructor at **eYouth**.

I'm a Computer Science graduate of **Assiut University** and a backend development intern at **O-projects**, building a multi-tenant SaaS API in Laravel.

## Toolbox

**Backend** Python, Django, FastAPI, PHP, Laravel<br>
**Data** PostgreSQL, MySQL, Redis, Supabase<br>
**Frontend** TypeScript, React<br>
**Everyday** Linux, Git, Docker

---

Hiring for a backend role, or want to talk architecture, contests or teaching? **[Send me an email](mailto:minaeissa26@gmail.com)**.
