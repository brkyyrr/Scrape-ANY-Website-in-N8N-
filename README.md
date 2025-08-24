# 🌐 Scrape ANY Website in N8N  
*(Herhangi Bir Web Sitesinden Veri Çekmek – N8N ile)*  

---

## 🎯 Amaç / Goal  

**TR:** Bu eğitimde, **N8N** kullanarak herhangi bir web sitesinden içerik çekmeyi (scraping) öğreneceksiniz.  
**EN:** In this tutorial, you’ll learn how to **scrape any website** using **N8N**.  

👉 HTML verisini alacağız, temizleyeceğiz, Gemini ile işleyip kişiselleştirilmiş mesajlara dönüştüreceğiz ve sonuçları **Google Sheets** içinde saklayacağız.  
👉 We’ll fetch HTML data, extract text, process it with Gemini to create personalized messages, and store results in **Google Sheets**.  

---

## 🛠️ Ön Hazırlık / Prerequisites  

**TR:**  
- Bir **N8N** hesabınız veya lokal kurulumunuz olmalı.  
- Bir **Google Sheets** hesabınız olmalı.  
- Bir **Gemini API key**’iniz olmalı.  

**EN:**  
- You must have an **N8N** account or local installation.  
- You must have a **Google Sheets** account.  
- You need an **Gemini API key**.  

---

## 📍 Adım Adım Eğitim / Step-by-Step Tutorial  

### 1️⃣ Google Sheets Lead List Oluşturma / Create a Lead List  

**TR:**  
1. Google Sheets’te yeni bir tablo açın.  
2. Örneğin bir sütuna “Website URLs” başlığı koyun.  
3. Scrape etmek istediğiniz web sitelerinin linklerini ekleyin.  

**EN:**  
1. Open a new Google Sheet.  
2. Add a column named “Website URLs”.  
3. Paste the website links you want to scrape.  

---

### 2️⃣ HTTP Request Node ile HTML Çekme / Fetch HTML with HTTP Request  

**TR:**  
1. N8N’de yeni bir workflow başlatın.  
2. **HTTP Request** node ekleyin.  
3. Metod: `GET`  
4. URL: Google Sheets’teki her web sitesi linki  
5. Çalıştırdığınızda, web sitesinin **ham HTML kodunu** alacaksınız.  

**EN:**  
1. Start a new workflow in N8N.  
2. Add an **HTTP Request** node.  
3. Method: `GET`  
4. URL: Each website link from Google Sheets.  
5. Run it → You’ll get the **raw HTML** of the website.  

---

### 3️⃣ HTML’den Metin Çıkarma / Extract Text from HTML  

**TR:**  
- HTML çıktısı çok karışıktır, bizim istediğimiz yalnızca **metin içerikleri**.  
- Bu yüzden HTTP Request çıktısını **HTML → Text** dönüştüren bir işlemden geçiriyoruz.  

**EN:**  
- The HTML output is messy; we only want the **text content**.  
- Process the HTTP output to convert **HTML → plain text**.  

---

### 4️⃣ Gemini ile Kişiselleştirilmiş Mesaj Oluşturma / Generate Personalized Message with Gemini  

**TR:**  
1. Bir **Gemini Node** ekleyin.    
2. System Prompt:  You are a helpful assistant. Extract the main message from the website text and write one personalized sentence only.
3. *(TR: Yardımcı bir asistansın. Web sitesindeki metinden ana mesajı çıkar ve yalnızca 1 kişiselleştirilmiş cümle yaz.)*  
4. Input olarak bir önceki adımdan gelen web sitesi metnini gönderin.  
5. Çalıştırın → Sonuç: Her site için **tek cümlelik kişiselleştirilmiş mesaj**.  

**EN:**  
1. Add an **Gemini Node**.  
2. System Prompt: *(see above)*  
3. Input = website text from previous step.  
4. Run → Output = **personalized one-sentence message** for each site.  

---

### 5️⃣ Google Sheets’e Kaydetme / Save to Google Sheets  

**TR:**  
- Son olarak bir **Google Sheets Node** ekleyin.  
- Çıktıdaki mesajları aynı satırdaki “Personalized Message” sütununa kaydedin.  

**EN:**  
- Finally, add a **Google Sheets Node**.  
- Save the generated messages into a new column called “Personalized Message”.  

---

## ✅ Sonuç / Conclusion  

**TR:** Artık N8N ile herhangi bir web sitesinden veri çekebilir, Gemini kullanarak metinleri işleyebilir ve kişiselleştirilmiş mesajlar üretebilirsiniz.  
**EN:** Now you can scrape any website with N8N, process the data using Gemini, and generate personalized messages automatically.  

---
