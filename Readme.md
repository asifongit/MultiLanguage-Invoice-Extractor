
# 🧾 MultiLanguage Invoice Extractor

A simple and fast web app that uses **Gemini 2.5 Flash** to extract information from invoices in any language using text + image input. Built with **Streamlit** and **Google Gemini API**.

---
<img src="images/image1.jpg" alt="Description for Image 1" width="49%" style="display: inline-block; margin-right: 1%;"> <img src="images/image2.jpg" alt="Description for Image 2" width="49%" style="display: inline-block;">

## 🚀 Features

- Upload invoice images (JPG, PNG)
- Ask any question about the invoice (e.g. total amount, date, customer name)
- Works for **multilingual** invoices
- Powered by **Gemini 2.5 Flash** (Free Tier Supported!)

---

## 🛠️ Setup Instructions

1. **Clone this repo**  
   ```bash
   git clone https://github.com/asifongit/MultiLanguage-Invoice-Extractor.git
   cd invoice-extractor
2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
3. **Add your Gemini API key**  
Create a `.env` file in the root directory and add:
   ```bash
   GOOGLE_API_KEY=your_api_key_here
4. Run the app
  
    ```bash
   streamlit run app.py
## 📸 How It Works

-   Upload an invoice image
    
-   Type your question (e.g. "What is the invoice date?")
    
-   Click **Submit**
    
-   You'll see an AI-generated response based on your image + question