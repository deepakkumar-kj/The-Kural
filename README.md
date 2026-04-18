# The Kural — Voices & Perceptions

A platform for sociological writing that travels beyond academic spaces — bringing knowledge into the commons.

Built by **Living Sociology Lab**.

---

## 🌐 Live Site

Deployed on Vercel: [https://thekural.in](https://thekural.in)

---

## 📁 Project Structure

```
The-Kural/
├── index.html        # Main website (single-page app)
├── vercel.json       # Vercel deployment config
├── .gitignore        # Git ignore rules
└── README.md         # This file
```

---

## 🚀 Deploying to Vercel

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → Import the GitHub repo
3. Vercel will auto-detect the static site — no build settings needed
4. Click **Deploy**

---

## 📧 EmailJS Setup (Contact Form & Newsletter)

To enable the contact form and newsletter:

1. Create a free account at [emailjs.com](https://www.emailjs.com)
2. Add an Email Service (Gmail or any inbox)
3. Create two Email Templates:
   - **Contact template** — variables: `{{from_name}}`, `{{from_email}}`, `{{subject}}`, `{{message}}`
   - **Newsletter template** — variable: `{{subscriber_email}}`
4. In `index.html`, replace these placeholders:
   - `YOUR_PUBLIC_KEY` → your EmailJS public key (in `<head>`)
   - `YOUR_SERVICE_ID` → your EmailJS service ID (in `sendContact` and `sendNewsletter` functions)
   - `YOUR_TEMPLATE_ID` → your contact template ID
   - `YOUR_NEWSLETTER_TEMPLATE_ID` → your newsletter template ID

---

## 🔐 Login

The team login modal currently shows a message directing users to contact `info@thekural.in`.

For a real login system, connect a backend such as:
- [Firebase Authentication](https://firebase.google.com/docs/auth)
- [Supabase Auth](https://supabase.com/auth)

---

## 📬 Contact

- Email: info@thekural.in
- Submissions: team.livingsociologylab@gmail.com
- Instagram: [@livingsociologylab](https://instagram.com/livingsociologylab)
