<div align="center">

# TruVy

**Verify once. Use anywhere. Portable, privacy first identity credentials for global finance.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-truvy.lovable.app-00ff88?style=for-the-badge)](https://truvy.lovable.app)
[![Backend](https://img.shields.io/badge/Backend-truvy--kyc--passport-blueviolet?style=for-the-badge)](https://github.com/josebleal/truvy-kyc-passport)
![Award](https://img.shields.io/badge/Code%20%26%20Croak-2nd%20place-gold?style=for-the-badge)

</div>

![TruVy home page](docs/screenshots/home.png)

## About

Every time someone opens a bank account, they upload their passport and repeat KYC from scratch, even if another bank verified them months ago. TruVy lets a person verify once with a trusted issuer and then share a signed credential with any bank, without ever sending raw documents.

This repo is the **web app**. The credential API (RSA signed JWTs, document extraction, sanctions screening) lives in [truvy-kyc-passport](https://github.com/josebleal/truvy-kyc-passport).

Built in 36 hours at Crebit's **Code & Croak** hackathon (March 2026), where our team placed **2nd** with all six backend tests passing in the live demo.

## Features

* **Verify:** upload an ID; document fields are extracted automatically
* **Credential:** receive a cryptographically signed identity credential
* **Wallet:** store the credential and add it to Apple Wallet
* **Share:** prove only what a bank needs (such as age or sanctions status) and open an account in minutes

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Backend | Node.js and Express on Railway ([repo](https://github.com/josebleal/truvy-kyc-passport)) |
| Crypto | RSA 2048 signed JWTs |
| AI | Claude Vision for document extraction |

## Run locally

```bash
git clone https://github.com/josebleal/truvy.git
cd truvy
npm install
npm run dev
```

## Author

**José Guilherme Brol Leal** · [LinkedIn](https://www.linkedin.com/in/josebleal) · [josebleal.me](https://josebleal.me)
