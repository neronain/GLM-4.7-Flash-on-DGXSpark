# GLM-4.7-Flash (MoE 30B-A3B) บน DGX Spark ด้วย SGLang

> รันบน **DGX Spark (GB10) เครื่องเดียว** · SGLang (Docker)
> ทดสอบจริงโดย **neronain** · <https://www.facebook.com/neronain.minidev>

🇬🇧 English: [README.en.md](README.en.md)

---

## สรุปใน 30 วินาที

| | |
|---|---|
| โมเดล | `zai-org/GLM-4.7-Flash` |
| Engine | SGLang (Docker) |
| Runtime image | `lmsysorg/sglang:latest` |
| ฮาร์ดแวร์ที่ทดสอบ | DGX Spark (GB10) เครื่องเดียว |
| หน่วยความจำที่ต้องมี | ~60 GB (bf16, active 3B) |
| ฟีเจอร์ | agentic · reasoning (glm47) · tool calling (glm47) · speculative decoding (EAGLE) |

MoE 30B ที่ active แค่ 3B — เร็วกว่าที่ขนาดบอกมาก และเก่งด้าน agentic/reasoning/coding

ใช้ **SGLang** ไม่ใช่ vLLM เพราะ RadixAttention จัดการ prompt ที่ซ้ำกันได้ดี (agentic workflow
ยิง system prompt เดิมทุกครั้ง) และรองรับ **speculative decoding แบบ EAGLE**

> ⚠️ **LMDS ยังไม่ generate controller ของ SGLang** — `lmds recipes` มีสูตรของโมเดลนี้ไว้อ้างอิง
> แต่ยังต้องรันด้วย docker compose ตามด้านล่าง

---

## วิธีที่แนะนำ: ใช้ LMDS สร้างให้

[LMDS](https://github.com/neronain/AutoDeployDGXProject) เก็บ**สูตรของโมเดลนี้ไว้ในตัวโปรแกรมแล้ว**
— ค่า image / parser / quantization ที่หน้านี้อธิบาย ถูกใส่ให้อัตโนมัติ **โดยไม่ต้องมี API key ของ LLM**

```bash
lmds recipes zai-org/GLM-4.7-Flash          # ดูสูตร + ที่มา
lmds deploy zai-org/GLM-4.7-Flash \
  --target dgx-spark-single --no-llm --yes
```

ได้ controller มาตรฐาน (ผ่าน `audit-controllers.py` 0 error 0 warning) ที่มีครบทั้ง
`download` · `verify-files` · `start` · `stop` · `status` · `logs` · `test-text` · `doctor`

### รันด้วย docker compose

```bash
docker compose up -d && docker compose logs -f
```

ค่าที่สำคัญ (อยู่ใน `docker-compose.yml`):

```text
--tool-call-parser glm47      --reasoning-parser glm47
--speculative-algorithm EAGLE --mem-fraction-static 0.85
--tp-size 1                   # ต้องตรงกับจำนวน GPU ที่ประกาศไว้ใน deploy.resources
```

`--tp-size` ที่ไม่ตรงกับจำนวน GPU จริงคือสาเหตุที่พบบ่อยที่สุดที่เซิร์ฟเวอร์ขึ้นไม่ได้

---

## ตรวจว่าใช้งานได้จริง

```bash
curl -s http://localhost:8000/v1/models | jq .
curl -s http://localhost:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"glm-4.7-flash","messages":[{"role":"user","content":"2+2=?"}],"max_tokens":32}'
```

ถ้าใช้ controller ของ LMDS: `./glm-4-7-flash-single.sh test-text`

---

## พังแล้วดูตรงไหน

| อาการ | ตรวจ |
|---|---|
| `/health` ไม่ตอบสักที | โมเดลใหญ่โหลดนานหลายนาที — ดู log ก่อนสรุปว่าค้าง |
| OOM ตอน warm-up | ลด `--gpu-memory-utilization` ทีละ 0.05 |
| `LocalEntryNotFoundError` ทั้งที่ไฟล์ครบ | HF cache อยู่คนละเลย์เอาต์ — ตั้ง `HF_HUB_CACHE` ให้ตรง |
| ดาวน์โหลดค้าง/ไฟล์ไม่ครบ | `verify-files` แล้ว `download` ซ้ำ (resume ได้) |
| ไม่รู้ว่ามีโมเดลอยู่ในเครื่องแล้วหรือยัง | `lmds scan` |

| เซิร์ฟเวอร์ไม่ขึ้น | `--tp-size` ไม่ตรงกับจำนวน GPU ใน `deploy.resources.reservations.devices.count` |
| OOM | ลด `--mem-fraction-static` ทีละ 0.05 |

---

## ที่มาและขอบเขต

- ทดสอบบน DGX Spark (GB10) เครื่องเดียว · SGLang latest · EAGLE speculative decoding

> **สถานะ**: ค่าที่ระบุในหน้านี้มาจากการรันจริงบนฮาร์ดแวร์ที่ระบุไว้ ไม่ใช่การประเมิน
> เครื่องต่างรุ่นอาจต้องปรับ context และ `--gpu-memory-utilization` เอง

## อ่านต่อ

- [AutoDeployDGXProject](https://github.com/neronain/AutoDeployDGXProject) — ตัวสร้าง controller อัตโนมัติจากลิงก์ Hugging Face
- [dgx-spark-all-controllers](https://github.com/neronain/dgx-spark-all-controllers) — controller สำเร็จรูป 22 ตัวสำหรับ DGX Spark
