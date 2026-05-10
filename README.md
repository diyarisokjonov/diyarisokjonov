<div align="center">

[![Fenrid](https://img.shields.io/badge/Fenrid-fenrid.com-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://fenrid.com)
&nbsp;&nbsp;
[![Alpha](https://img.shields.io/badge/Private_Alpha-May_2026-FF6B00?style=for-the-badge)]()
&nbsp;&nbsp;
[![Waitlist](https://img.shields.io/badge/Waitlist-Open-22C55E?style=for-the-badge)](https://fenrid.com)

</div>

<br>

I am an 18 year old solo developer. I built Fenrid over seven months alongside high school.

Fenrid is a community platform built as a Discord alternative with end-to-end encrypted DMs, native events and giveaways, and voice/video infrastructure. Every message is encrypted client-side before it reaches the server. Keys exist only on the user's device.

<br>

## Encryption

```text
Passphrase
→ PBKDF2 (SHA-256 · 600,000 iterations · random salt)
→ HKDF (SHA-256)
→ X25519 key pair
Per message
→ ECIES with AES-256-GCM
→ Unique IV per message
→ Keys generated and destroyed per session
```

<div align="center">

![Web Crypto API](https://img.shields.io/badge/Web_Crypto_API-only-000000?style=flat-square)
&nbsp;&nbsp;
![X25519](https://img.shields.io/badge/X25519-Key_Exchange-1a1a2e?style=flat-square)
&nbsp;&nbsp;
![PBKDF2](https://img.shields.io/badge/PBKDF2-600k_iterations-1a1a2e?style=flat-square)
&nbsp;&nbsp;
![AES-256-GCM](https://img.shields.io/badge/AES--256--GCM-Per_Message-1a1a2e?style=flat-square)

</div>

<br>

## Stack

Frontend: Next.js 16, TypeScript. Backend: Supabase. Voice/Video: LiveKit. Storage: Cloudflare R2. Hosting: Vercel. Payments: Stripe.

<br>

## Planned Features (not yet built)

<table>
<tr>
<td width="50%">

**Shared Channels**

Two independent servers bridge a specific channel natively. Messages post to both in real time. No bots, no webhooks, no polling.

**Broadcast Mode**

An organizer in a parent voice channel pushes audio to all nested sub-channels simultaneously. Members stay in their rooms.

</td>
<td width="50%">

**FenridAI**

A server-scoped AI layer. Mention-triggered, zero data retention, native access to server metadata including event schedules and giveaway states.

**Native Events and Giveaways**

Built directly into the platform. No third-party bots, no external permissions, no broken webhooks.

</td>
</tr>
</table>

<br>

<div align="center">

[![fenrid.com](https://img.shields.io/badge/Join_the_waitlist_at_fenrid.com-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://fenrid.com)

</div>
