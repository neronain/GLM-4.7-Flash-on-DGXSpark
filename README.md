
---

# 🚀 คู่มือการรัน GLM-4.7-Flash บน Local ด้วย SGLang และ Docker

บทความนี้เป็นคู่มือสำหรับการใช้งานและ Deploy โมเดล **GLM-4.7-Flash** ผ่าน **SGLang** บนเครื่อง Local หรือ Server ของคุณ โดยใช้ `docker-compose` เพื่อลดปัญหาความยุ่งยากของการจัดการ Environment และ Dependency

🔗 **ลิงก์อ้างอิงโมเดล (Hugging Face):** [unsloth/GLM-4.7-Flash](https://huggingface.co/unsloth/GLM-4.7-Flash) และ [zai-org/GLM-4.7-Flash](https://huggingface.co/zai-org/GLM-4.7-Flash)

## 🌟 ทำไมต้อง GLM-4.7-Flash + SGLang?

* **GLM-4.7-Flash:** เป็นโมเดลสถาปัตยกรรม MoE (30B-A3B) ที่ทรงพลังมากในกลุ่มโมเดลขนาด 30B โดดเด่นด้าน Agentic, Reasoning และ Coding
* **SGLang:** เป็นเอนจินที่มีการจัดการหน่วยความจำ (RadixAttention) ที่ฉลาดมาก เหมาะสำหรับงานที่ต้องทำ Prompt ซ้ำๆ (Agentic Workflow) และรองรับฟีเจอร์ **Speculative Decoding (EAGLE)** ทำให้เจนเนอเรตข้อความได้เร็วกว่าปกติมหาศาล

---

## 🛠️ สิ่งที่ต้องเตรียม (Prerequisites)

ก่อนเริ่มต้น กรุณาตรวจสอบให้แน่ใจว่าเครื่องของคุณมี:

1. การ์ดจอ NVIDIA (VRAM แนะนำ 24GB ขึ้นไปสำหรับการตั้งค่าปกติ)
2. ติดตั้ง `Docker` และ `Docker Compose`
3. ติดตั้ง `NVIDIA Container Toolkit` เรียบร้อยแล้ว (เพื่อให้ Docker มองเห็น GPU)
4. บัญชี Hugging Face และ Access Token (สร้างได้ที่ [Settings -> Tokens](https://huggingface.co/settings/tokens))

---

## ⚙️ วิธีการติดตั้งและ Deploy

### ขั้นตอนที่ 1: สร้างไฟล์ `docker-compose.yml`

สร้างโฟลเดอร์สำหรับโปรเจกต์ และสร้างไฟล์ `docker-compose.yml` โดยใส่โค้ดด้านล่างนี้ลงไป (ค่าเริ่มต้นนี้ตั้งไว้สำหรับเครื่องที่มี **GPU 1 ใบ**)

```yaml
services:
  sglang-glm:
    image: lmsysorg/sglang:latest
    container_name: sglang_glm47
    restart: unless-stopped
    ports:
      - "8000:8000"
    volumes:
      # เก็บ Cache ไว้ในเครื่อง เพื่อไม่ต้องดาวน์โหลดโมเดลใหม่ทุกครั้งที่รัน Docker
      - ~/.cache/huggingface:/root/.cache/huggingface
    environment:
      - HF_TOKEN=${HF_TOKEN:-}
    # [สำคัญ] สำหรับการทำงานที่รวดเร็วและรองรับ Multi-GPU ในอนาคต
    shm_size: "32gb"
    ipc: host  
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1  # หากมี GPU หลายใบ ให้แก้ตัวเลขนี้ (เช่น 2 หรือ 4)
              capabilities: [gpu]
    command:
      - python3
      - -m
      - sglang.launch_server
      - --model-path
      - zai-org/GLM-4.7-Flash
      - --tp-size
      - "1"     # ต้องตั้งให้ตรงกับ count ด้านบน (จำนวน GPU ที่ใช้)
      - --tool-call-parser
      - glm47
      - --reasoning-parser
      - glm45
      - --speculative-algorithm
      - EAGLE
      - --speculative-num-steps
      - "3"
      - --speculative-eagle-topk
      - "1"
      - --speculative-num-draft-tokens
      - "4"
      - --mem-fraction-static
      - "0.8"
      - --served-model-name
      - glm-4.7-flash
      - --host
      - 0.0.0.0
      - --port
      - "8000"

```

> **📌 ข้อควรระวัง (Tips):**
> * `ipc: host` และ `shm_size: "32gb"` เป็นสิ่งจำเป็นมาก หากไม่มี อาจทำให้คอนเทนเนอร์ล่ม (Crash) ได้
> * `--tp-size` (Tensor Parallelism) ต้องตั้งให้เท่ากับจำนวน GPU (`count`) ที่เราอนุญาตให้ Docker ใช้
> 
> 

### ขั้นตอนที่ 2: รัน Docker Compose

รันคำสั่งด้านล่างในเทอร์มินัล (อย่าลืมแทนที่ `YOUR_HF_TOKEN` ด้วย Token ของคุณเอง):

```bash
HF_TOKEN="YOUR_HF_TOKEN" docker compose up -d

```

*(⚠️ คำเตือน: อย่า push token ส่วนตัวของคุณขึ้น public repository เด็ดขาด)*

### ขั้นตอนที่ 3: ตรวจสอบสถานะ

หลังจากสั่งรันแล้ว ระบบจะทำการดาวน์โหลดน้ำหนักโมเดล (Weights) ซึ่งอาจใช้เวลาสักครู่ ขึ้นอยู่กับความเร็วอินเทอร์เน็ต สามารถดู Log การทำงานได้ด้วยคำสั่ง:

```bash
docker compose logs -f

```

เมื่อเห็นข้อความที่ระบุว่า Server is running ที่ `[http://0.0.0.0:8000](http://0.0.0.0:8000)` ถือว่าพร้อมใช้งาน!

---

## 💬 การทดสอบใช้งาน (API Testing)

SGLang มี API ที่ทำงานเข้ากันได้กับ OpenAI เต็มรูปแบบ (OpenAI-Compatible API) คุณสามารถทดสอบยิง Request ง่ายๆ ผ่าน `curl`:

```bash
curl -X POST "http://localhost:8000/v1/chat/completions" \
     -H "Content-Type: application/json" \
     -d '{
       "model": "glm-4.7-flash",
       "messages": [
         {
           "role": "system",
           "content": "You are a helpful assistant."
         },
         {
           "role": "user",
           "content": "ช่วยอธิบายหลักการทำงานของ Docker ให้ฟังหน่อย"
         }
       ]
     }'

```

---

## 📝 วิธีการปิดระบบ

หากต้องการหยุดการทำงานของโมเดล ให้ใช้คำสั่ง:

```bash
docker compose down

```

---
