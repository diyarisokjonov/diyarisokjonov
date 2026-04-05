<div align="center">

[![Fenrid](https://img.shields.io/badge/Fenrid-fenrid.com-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://fenrid.com)
&nbsp;&nbsp;
[![Alpha](https://img.shields.io/badge/Private_Alpha-May_2026-FF6B00?style=for-the-badge)]()
&nbsp;&nbsp;
[![Waitlist](https://img.shields.io/badge/Waitlist-Open-22C55E?style=for-the-badge)](https://fenrid.com)

</div>

---

### What I am building

Fenrid is a community platform built on a zero-knowledge architecture. Every direct message is end-to-end encrypted using cryptography.

The encryption stack processes your passphrase through 600,000 PBKDF2 iterations, derives keys via HKDF, performs X25519 key exchange, and encrypts each message independently with AES-256-GCM. Keys exist only on your device. They are never transmitted. Server administrators have no technical mechanism to access message content.

Beyond encryption, Fenrid replaces the fragile bot ecosystems that community managers have been patching for a decade: native events, giveaways, roles, cross-server channel bridging through Shared Channels, and a zero-retention AI layer that processes nothing permanently.

---

### Cryptographic foundation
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

---

### Planned integrations

<table>
<tr>
<td width="50%">

**Shared Channels**
Two independent servers bridge a specific channel natively. Messages post to both in real time. No bots, no webhooks, no polling. The bridging is built into the platform infrastructure. Your partnerships will be more **seamless, integrated, and secure than ever before.**

**Broadcast Mode**
An organizer in a parent voice channel pushes audio to all nested sub-channels simultaneously. Members stay in their rooms. **Perfect for town halls, tournaments with groups, large-scale events, and synchronized briefings.**

</td>
<td width="50%">

**FenridAI**
A server-scoped AI layer. Mention-triggered, zero data retention, native access to server metadata including event schedules and giveaway states. Server owners configure a custom system prompt within defined security boundaries. **Intelligence that understands your community context.**

**Native Events and Giveaways**
Events and giveaways are built directly into the platform. No third-party bots required, no external permissions, no broken webhooks. Community leaders run large-scale events and prize distributions natively. **Reliability and engagement, baked right into the core.**

</td>
</tr>
</table>


---

<div align="center">


[![fenrid.com](https://img.shields.io/badge/Join_the_waitlist_at_fenrid.com-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://fenrid.com)


</div>
