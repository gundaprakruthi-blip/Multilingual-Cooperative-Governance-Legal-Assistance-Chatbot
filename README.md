# Multilingual Cooperative Governance & Legal Assistance Chatbot (Sahakara Mitra)

A bilingual (**English & Kannada**) civic-tech web application designed to empower cooperative society members and farmers with accessible legal information, crop insurance rules, government schemes, voice interaction, and a direct grievance redressal system.

---

## Problem Statement
Cooperative society members and farmers often face barriers understanding their statutory rights, crop insurance rules (PMFBY / Samrakshane), zero-interest loan eligibility, and formal complaint procedures because official documents and portals are predominantly in English or complex legal terminology.

---

## Key Features

1. **Bilingual Interface (English & ಕನ್ನಡ):**
   - Instant one-click toggle in the header switches all UI labels, quick prompts, FAQs, grievance forms, and chatbot responses between English and Kannada.
2. **26 Curated Farmer & Cooperative FAQs:**
   - Searchable and filterable across four key categories:
     - **Cooperative Rights (7):** PACS membership, voting rights (`One Member, One Vote`), AGM rules, audit inspection, dividends, and board reservations.
     - **Crop Insurance (7):** PMFBY / Samrakshane enrollment, subsidized premium shares (`2%` Kharif / `1.5%` Rabi), `72-hour` crop damage reporting (`14447`), and post-harvest coverage.
     - **Government Schemes (6):** `0%` interest crop loans up to ₹5 Lakhs, FRUITS ID, Yashasvini Health Insurance, Kisan Credit Card (KCC), and Bhoomi RTC/Pahani downloads.
     - **Grievance & Legal (6):** Section 70 disputes under the Karnataka Co-operative Societies Act, protection against illegal property seizure, KSLSA free legal aid (`15100`), and Janaspandana (`1902`).
3. **Voice Input & Read-Aloud Accessibility:**
   - Integrated **Web Speech API** microphone support (`en-IN` and `kn-IN`) for hands-free voice queries and grievance dictation.
   - **Listen** button on chatbot replies using browser Text-to-Speech so farmers can hear answers spoken aloud.
4. **Integrated Grievance Form & Google Sheets Log:**
   - Allows members to submit formal complaints with district, society name, category, and description.
   - Generates a unique tracking Receipt ID (`COOP-YYYY-XXXX`), logs entries into a structured table view, and provides **one-click CSV export** for Google Sheets / Registrar review.
5. **Verified Official Portal Directory:**
   - Direct links to **Sahakara Sindhu**, **Samrakshane**, **PMFBY**, **FRUITS**, **Bhoomi Land Records**, **Raita Mitra**, and **KSLSA**.

---

## Project Structure

```text
├── index.html   # Complete single-file web application (HTML, Tailwind CSS, JS, Bilingual KB)
└── README.md    # Project documentation, setup, and deployment instructions
```

---

## How to Run Locally

1. Download `index.html` and `README.md` into the same folder.
2. Double-click `index.html` to open it in any modern browser (**Google Chrome** or **Microsoft Edge** recommended for full Kannada Voice Recognition and Text-to-Speech support).

---

## How to Host Online for Free (Get a Shareable Link)

You can deploy `index.html` for free in under 2 minutes using any static hosting provider:

### Option A: GitHub Pages (Recommended)
1. Create a new public repository on [GitHub](https://github.com).
2. Upload `index.html` and `README.md` to the repository.
3. Go to **Settings → Pages**.
4. Under **Source**, select **Deploy from a branch**, choose `main` (`/root`), and click **Save**.
5. Your live URL (`https://<your-username>.github.io/<repo-name>/`) will be active within 1–2 minutes.

### Option B: Netlify Drop
1. Visit [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop the folder containing `index.html` onto the page to get an instant `.netlify.app` link.

---

## Optional: Enabling Open-Ended AI Responses

Out of the box, the chatbot works **100% offline/client-side** using its built-in 26-question bilingual knowledge base and smart keyword matcher. To enable open-ended generative AI answers for custom questions:

1. Obtain a free API key from [Google AI Studio](https://aistudio.google.com/).
2. Open `index.html` in any text editor and locate line ~566:
   ```javascript
   const apiKey = "";
   ```
3. Paste your API key inside the quotes and save the file.
