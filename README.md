# 🚀 Day 4: Custom AI Integration & Auto-Looping with n8n

## 📝 What I Did Today
Today's focus was on transforming a static workflow into a dynamic, AI-powered automation system. I successfully integrated **Meta's Llama-3-8b-instruct** model (via OpenRouter's free API) directly into n8n. Instead of using default nodes, I built a custom API call using the HTTP Request node. I also connected a Google Sheet database to fetch multiple user records, allowing n8n's native auto-looping to generate and send highly personalized welcome emails to multiple leads simultaneously.

## 🐛 Issues Faced & 🛠️ How I Fixed Them

**1. Native OpenAI Node Compatibility Issue**
* **Issue:** The default n8n OpenAI node threw an `invalid_prompt` error because OpenRouter's free tier doesn't support n8n's hidden `store` parameter.
* **Fix:** I completely bypassed the native node and built a custom **HTTP Request** node from scratch. I manually configured the POST request, headers, and JSON body to take full control of the API call.

**2. Authentication & JSON Parsing Errors**
* **Issue:** Faced `401 Missing Authentication header` and `JSON parsing` errors while setting up the custom HTTP Request.
* **Fix:** Corrected the Authorization header format (`Bearer <API_KEY>`) and switched the JSON body to n8n's **Expression mode** (`={ ... }`). I used string concatenation (`+`) to inject dynamic variables safely without breaking the JSON structure.

**3. "Undefined" Data in Email Node**
* **Issue:** The Send Email node showed `[undefined]` for the recipient's email address and couldn't process the loop properly.
* **Fix:** Re-mapped the workflow data perfectly. I pulled the recipient's email directly from the `Google Sheets` node and the generated message from the `HTTP Request` node's output (`choices[0].message.content`), successfully triggering n8n's auto-looping mechanism.

**4. Unwanted Subject Lines in the Email Body**
* **Issue:** The AI model was generating its own subject line and including it inside the main email body, making it look unprofessional.
* **Fix:** Applied **Prompt Engineering**. I updated the AI prompt with strict instructions: *"Important: Provide only the email body. Do NOT include a subject line."* I then manually set a clean, dynamic subject line in the SMTP node.

## 🎯 Key Takeaways
* Learned to manually troubleshoot and bypass API limitations using raw HTTP Requests.
* Mastered JSON payload configuration using n8n expressions.
* Successfully implemented batch processing (Auto-Looping) without needing a dedicated loop node.