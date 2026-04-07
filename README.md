# LLM Performance Evaluation: Cloud vs Open-Source Models

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Gemini](https://img.shields.io/badge/LLM-Google_Gemini_2.5_Flash-green)
![Groq](https://img.shields.io/badge/LLM-Groq-orange)

## Objective
โปรเจกต์นี้จัดทำขึ้นเพื่อทดลองและประเมินผลประสิทธิภาพของ AI Models ระหว่าง **Gemini 2.5 Flash** และ **Llama-3.1 8B** เพื่อหาความเหมาะสมในการนำไปใช้งานจริง โดยวัดผลในด้านความถูกต้องของภาษาไทย และความเร็วในการประมวลผล (Latency)

## Tech Stack & Tools
* **Cloud AI:** Google Gemini API (`gemini-2.5-flash`)
* **Open-source AI:** Meta Llama 3.1 8B (via Groq)
* **Language & Libraries:** Python, Pandas, Matplotlib, Dotenv

## Methodology
ทำการป้อนชุดคำถาม (Prompts) ที่เน้นการใช้ตรรกะและคณิตศาสตร์เป็นภาษาไทยให้กับทั้งสองโมเดลพร้อมกัน และทำการจับเวลาประมวลผล (Time to First Token / Total Latency)

## Results & Visualizations
### เปรียบเทียบคำตอบ และ Latency
<img width="611" height="581" alt="image" src="https://github.com/user-attachments/assets/03500b28-2ea6-4cd1-a5e3-26902d24f479" />



### เปรียบเทียบ Latency
<img width="527" height="362" alt="image" src="https://github.com/user-attachments/assets/8c9d7aae-6417-48d1-a5a4-7e0d63bbfd4b" />


## Business Recommendation
จากการทดสอบเบื้องต้น พบว่า:
1. **Llama-3.1 (via Groq):** ทำเวลาประมวลผลได้รวดเร็วกว่าอย่างมาก เหมาะสำหรับระบบที่ต้องการการโต้ตอบแบบ Real-time และสามารถนำโมเดลมา Deploy แบบ On-premise เพื่อรักษาความลับข้อมูลบริษัทได้
2. **Gemini 2.5 Flash:** แม้จะใช้เวลาประมวลผลนานกว่าเล็กน้อย แต่ให้คำตอบละเอียดกว่า ไม่ต้องลงทุนตั้งค่า Server เหมาะกับงานที่ต้องการความแม่นยำและลดต้นทุนด้าน Infrastructure

## How to Run
1. Clone repository นี้: `git clone https://github.com/Folkk2/llm-evaluation.git`
2. ติดตั้ง Dependencies: `pip install -r requirements.txt`
3. นำ API Keys จาก Google AI Studio และ GroqCloud มาใส่ในไฟล์โค้ด
4. รันไฟล์ `llm_evaluation.ipynb`





