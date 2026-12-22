# ชุดแม่แบบ Google Colab — AI & ML Workshop (สสจ.ขอนแก่น)

คลังสมุดงานพร้อมชุดข้อมูล (`data/`) และหน้าเว็บ **Gradio (`share=True, inline=True`)** ในตัว สำหรับเปิดรันบน **Google Colab** ได้ในคลิกเดียว โดยผู้เรียนไม่ต้องอัปโหลดไฟล์เอง

- **Repository:** https://github.com/atprogrammer/kkpho-ai-ml-workshop
- **ผู้จัดทำ:** นายกนกศักดิ์ ศักดิ์คำแหง — นักวิชาการคอมพิวเตอร์ชำนาญการ กลุ่มงานสุขภาพดิจิทัล สสจ.ขอนแก่น

## คลิกเดียวเปิดใน Google Colab (ทั้ง 9 Lab)

| Lab | หัวข้อ | Runtime แนะนำ | Gradio UI | เปิดใน Google Colab |
| :---: | :--- | :---: | :--- | :---: |
| **1.1** | คัดกรองความเสี่ยงโรคเบาหวาน (Random Forest) | `CPU` | กรอกค่าสุขภาพ 8 ค่า + ตัวอย่างด่วน | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atprogrammer/kkpho-ai-ml-workshop/blob/main/01.1_Diabetes_ML_Colab.ipynb) |
| **1.2** | คัดกรองมะเร็งเต้านม WDBC (`1=มะเร็ง, 0=ปกติ`) | `CPU` | ทดสอบเคสจริง 569 ราย / ปรับค่าเซลล์ | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atprogrammer/kkpho-ai-ml-workshop/blob/main/01.2_BreastCancer_ML_Colab.ipynb) |
| **02** | จำแนกภาพสุนัข–แมว (ResNet-18) | `T4 GPU` / CPU | อัปโหลดภาพจำแนกสุนัข–แมว | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atprogrammer/kkpho-ai-ml-workshop/blob/main/02_CatsDogs_CNN_Colab.ipynb) |
| **2.1** | ตรวจจับวัตถุสำเร็จรูป (YOLOv8n COCO) | `CPU` / `T4 GPU` | ตรวจจับภาพนิ่ง กล้องเว็บแคม และวิดีโอ | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atprogrammer/kkpho-ai-ml-workshop/blob/main/02.1_YOLO_Pretrained_Colab.ipynb) |
| **2.2** | ตรวจจับและนับเม็ดเลือด (YOLO BCCD) | `T4 GPU` | นับ RBC / WBC / Platelets | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atprogrammer/kkpho-ai-ml-workshop/blob/main/02.2_YOLO_BloodCells_Colab.ipynb) |
| **03** | สร้าง Mini-GPT ภาษาไทยจากศูนย์ | `T4 GPU` / CPU | แชท + Top-5 Next-Token Inspector | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atprogrammer/kkpho-ai-ml-workshop/blob/main/03_MiniGPT_FromScratch_Colab.ipynb) |
| **04** | Fine-Tune LLM ด้วย LoRA (`Qwen2.5-0.5B`) | `T4 GPU` | เทียบ Base Model vs LoRA | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atprogrammer/kkpho-ai-ml-workshop/blob/main/04_Qwen_LoRA_Colab.ipynb) |
| **05** | แชทบอทองค์กร สสจ.ขอนแก่น (LoRA) | `T4 GPU` | ห้องแชท สสจ.ขอนแก่น | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atprogrammer/kkpho-ai-ml-workshop/blob/main/05_KKPHO_Chatbot_LoRA_Colab.ipynb) |
| **06** | LLM + RAG เอกสาร สสจ.ขอนแก่น | `CPU` (+ Gemini Key) | เทียบไม่ใช้ RAG vs ใช้ RAG | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/atprogrammer/kkpho-ai-ml-workshop/blob/main/06_LLM_RAG_KKPHO_Colab.ipynb) |

> **หมายเหตุสำหรับ Lab 07 (Image Diffusion — Qwen-Image 2.1 Turbo):** ต้องใช้ ComfyUI GPU Server จึงสาธิตผ่านเครื่องอบรมภายใน (`http://192.168.22.202:8888/proxy/8508/`)

## วิธีใช้งานสำหรับผู้เรียน
1. กดปุ่ม **Open In Colab** ของ Lab ที่ต้องการเรียน
2. สำหรับ Lab ที่ระบุ **`T4 GPU`** ให้ไปที่เมนู `Runtime → Change runtime type → T4 GPU → Save`
3. กด `Runtime → Run all` (เซลล์แรกจะดึงชุดข้อมูลจาก GitHub Repo นี้ให้อัตโนมัติ)
4. เมื่อรันถึงเซลล์สุดท้าย หน้าเว็บ **Gradio** จะแสดงขึ้นใน Notebook พร้อมลิงก์เปิดบนมือถือได้ทันที
5. หากต้องการบันทึกงานที่แก้ไขเอง ให้กด `File → Save a copy in Drive`
