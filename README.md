# 📱 Selfie UPI QR Scanner

A lightweight, serverless web utility built to scan Indian UPI QR codes using a smartphone's **front-facing (selfie) camera** or via **image upload from the photo gallery**. 

[👉 Click Here to Open the Live App!] (https://qrcodescannerupi.netlify.app)
<!-- Tip: Replace the URL above with your actual Netlify live link so users can click it instantly -->

---

## 🛑 The Problem This Solves
Imagine standing at a local grocery store checkout counter, and your smartphone's primary back camera suddenly glitches, cracks, or refuses to focus. You cannot scan the vendor's UPI QR code to pay. 

This mobile-first web app serves as an instant fail-safe workaround. It forces browser integration with your front camera or allows you to snap a photo/screenshot of the vendor's code and decode it directly through your photo gallery.

## ✨ Features
* **Selfie Camera Integration:** Automatically bypasses the broken back camera configuration and fires up the user-facing lens.
* **Gallery Upload Support:** Upload a photo or a screenshot of any QR code directly from your device storage.
* **Smart UPI Parser:** Strips away long, messy deep-link parameters (`upi://pay?pa=...`) and displays the **exact, clean UPI ID** (e.g., `merchant@okaxis`).
* **One-Click Clipboard Copy:** Copies the clean UPI address instantly so you can switch over and paste it seamlessly into financial apps like **FamPay**, PhonePe, Google Pay, or Paytm.
* **100% Client-Side & Private:** No backend, no database, and no data tracking. The image processing happens entirely on your local device browser. Your financial information never touches a server.

---

## 🛠️ Built With
* **HTML5** & **CSS3** (Responsive, mobile-first design UI)
* **JavaScript (Vanilla)**
* [html5-qrcode](https://github.com/mebjas/html5-qrcode) - An open-source end-to-end QR code scanning library.

---

## 🚀 How to Run/Host This Yourself

Because mobile browsers heavily guard device hardware components for privacy, **camera access will fail on insecure connections (`http://`)**. The application must be run over `localhost` or an `https://` secure connection.

### Quick Cloud Deployment (Free)
1. Drop the `index.html` file into **Netlify Drop** or enable **GitHub Pages** under your repository settings.
2. Both platforms will provision a secure `https://` SSL certificate automatically.
3. Open the link on your smartphone browser, tap **Allow Camera Permissions**, and begin scanning.

### Local Machine Testing
If you want to test modifications locally on your network:
1. Open your terminal inside the project directory and run a local server:
   ```bash
   python -m http.server 8000
