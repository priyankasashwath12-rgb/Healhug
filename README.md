# Healhug
Heal Hug is a home nursing service website with customer booking and nurse registration. Data is stored in Google Sheets and leads are sent via WhatsApp. Mobile-friendly, fast, and designed for real-world healthcare service operations.
# 💙 Heal Hug – Home Healthcare Website

Heal Hug is a simple, mobile-friendly home healthcare platform that connects patients with trained nurses for care at home. It is designed as a practical MVP to capture leads, store data, and convert inquiries via WhatsApp.

---

## 🚀 Features

* 👩‍⚕️ Nurse Booking System (Customer Form)
* 📝 Nurse Registration (Hiring Form)
* 📊 Google Sheets Database Integration
* 💬 WhatsApp Lead Conversion
* 📱 Mobile Responsive Design
* 🎨 Clean UI with Background & Glass Effect

---

## 🛠️ Tech Stack

* HTML
* CSS
* JavaScript
* Google Apps Script (Backend)
* Google Sheets (Database)
* WhatsApp API

---

## 📸 Screenshots

* Homepage with hero section
* Services section
* Customer booking form
* Nurse registration form

*(Add screenshots here after uploading images)*

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/healhug-website.git
```

---

### 2️⃣ Open Project

* Open `index.html` in your browser
* Or use Live Server in VS Code

---

### 3️⃣ Setup Google Sheets Database

1. Create a Google Sheet
2. Add columns:

```
Type | Name | Phone | Service | Address | Qualification | Experience | Date
```

---

### 4️⃣ Setup Google Apps Script

1. Go to **Extensions → Apps Script**
2. Paste this code:

```javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);

  sheet.appendRow([
    data.type,
    data.name,
    data.phone,
    data.service || "",
    data.address || "",
    data.qual || "",
    data.exp || "",
    new Date()
  ]);

  return ContentService.createTextOutput("OK");
}
```

---

### 5️⃣ Deploy Script

* Deploy → New Deployment
* Type: Web App
* Execute as: Me
* Access: Anyone
* Copy the Web App URL

---

### 6️⃣ Connect to Website

Update your JavaScript:

```javascript
const API = "YOUR_SCRIPT_URL_HERE";
```

---

## 📲 How It Works

1. User fills form
2. Data is sent to Google Sheets
3. WhatsApp opens with pre-filled message
4. Admin receives lead instantly

---

## 🌐 Deployment

Use GitHub Pages:

1. Go to **Settings → Pages**
2. Select branch: `main`
3. Your site will be live at:

```
https://yourusername.github.io/healhug-website/
```

---

## 💡 Future Improvements

* Admin Dashboard UI
* Login system for nurses
* Payment integration
* Real backend (Node.js / Firebase)
* Auto nurse assignment

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork this repo and submit a pull request.

---

## 📞 Contact

📧 [priyankasashwath12@gmail.com](mailto:priyankasashwath12@gmail.com)
📧 [thejavathintej2927@gmail.com](mailto:thejavathintej2927@gmail.com)
📞 8431474212 / 9380876915

---

## 💙 Tagline

**We Care, You Heal**

---
