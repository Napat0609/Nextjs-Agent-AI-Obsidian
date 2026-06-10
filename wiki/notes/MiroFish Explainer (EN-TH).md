---
type: note
title: MiroFish Explainer (EN-TH)
created: 2026-06-10
updated: 2026-06-10
tags: [mirofish, summary, bilingual]
sources: 1
status: mature
---

# MiroFish Explainer (EN / TH)

A bilingual summary of [[entities/MiroFish]], derived from [[sources/MiroFish (GitHub README)]]. See also [[overview]].

---

## MiroFish — Summary (English)

**MiroFish** is an open-source, multi-agent **AI prediction engine** — its tagline is "a simple and universal swarm intelligence engine, predicting anything."

**The core idea.** Instead of fitting one statistical model to data, MiroFish builds a **parallel digital world** — a simulated society of thousands of AI agents, each with its own personality, long-term memory, and behavioral logic ([[concepts/Agent Persona and Memory]]). You feed it "seed material" from the real world (breaking news, a policy draft, financial signals, or even a novel), the agents interact and socially evolve, and you read the **emergent collective behavior** as a forecast ([[concepts/Swarm Intelligence]]). The pitch: *rehearse the future in a digital sandbox, and win decisions after countless simulations.* You can also inject changes mid-simulation from a "God's-eye view" to test "what if" scenarios.

**How it works (5 stages)** — see [[concepts/MiroFish Workflow]]:
1. **Graph Building** — extract the seed info and organize it into a knowledge graph ([[concepts/GraphRAG]]).
2. **Environment Setup** — generate agent personas from the entity relationships.
3. **Simulation** — run the agent society in parallel ([[concepts/Multi-agent Simulation]]), updating their memories over time.
4. **Report Generation** — a "ReportAgent" analyzes the result and writes the prediction report.
5. **Deep Interaction** — you can chat with any agent in the world, or with the ReportAgent.

**Uses:** macro (a zero-risk lab for testing policy or PR decisions) and micro (creative play — e.g. predicting the lost ending of *Dream of the Red Chamber*).

**Stack:** built on [[entities/OASIS]] ([[entities/CAMEL-AI]]'s social-simulation engine), uses [[entities/Zep]] for agent memory, and any OpenAI-compatible LLM (Qwen-plus recommended). Incubated by [[entities/Shanda Group]].

**Caveat:** this is all from the project's own README — there's **no published accuracy/validation data**, so treat the claims as aspirational.

---

## MiroFish — สรุป (ภาษาไทย)

**MiroFish** คือ **เครื่องมือ AI สำหรับการพยากรณ์** แบบโอเพนซอร์สที่ใช้เทคโนโลยี multi-agent (เอเจนต์หลายตัว) สโลแกนคือ "เครื่องยนต์ปัญญาแบบกลุ่ม (swarm intelligence) ที่เรียบง่ายและใช้ได้ทั่วไป พยากรณ์ได้ทุกสิ่ง"

**แนวคิดหลัก** แทนที่จะใช้โมเดลสถิติตัวเดียวมาวิเคราะห์ข้อมูล MiroFish จะสร้าง **โลกดิจิทัลคู่ขนาน** — สังคมจำลองที่มีเอเจนต์ AI หลายพันตัว แต่ละตัวมีบุคลิก ความทรงจำระยะยาว และตรรกะพฤติกรรมเป็นของตัวเอง คุณป้อน "ข้อมูลตั้งต้น" จากโลกจริง (เช่น ข่าวด่วน ร่างนโยบาย สัญญาณการเงิน หรือแม้แต่นิยาย) จากนั้นเอเจนต์จะปฏิสัมพันธ์และวิวัฒน์ทางสังคม แล้วเราอ่าน **พฤติกรรมรวมหมู่ที่เกิดขึ้น (emergence)** เป็นผลพยากรณ์ จุดขายคือ *"ซ้อมอนาคตในแซนด์บ็อกซ์ดิจิทัล แล้วตัดสินใจได้แม่นยำหลังจำลองนับครั้งไม่ถ้วน"* และยังสามารถแทรกตัวแปรกลางคันแบบ "มุมมองพระเจ้า" เพื่อทดสอบสถานการณ์ "ถ้า...จะเกิดอะไรขึ้น" ได้

**ขั้นตอนการทำงาน (5 ขั้น):**
1. **สร้างกราฟความรู้ (Graph Building)** — ดึงข้อมูลตั้งต้นมาจัดเป็นกราฟความรู้ (GraphRAG)
2. **ตั้งค่าสภาพแวดล้อม (Environment Setup)** — สร้างบุคลิกเอเจนต์จากความสัมพันธ์ของข้อมูล
3. **จำลอง (Simulation)** — รันสังคมเอเจนต์แบบขนาน พร้อมอัปเดตความทรงจำตามเวลา
4. **สร้างรายงาน (Report Generation)** — "ReportAgent" วิเคราะห์ผลและเขียนรายงานพยากรณ์
5. **ปฏิสัมพันธ์เชิงลึก (Deep Interaction)** — คุณคุยกับเอเจนต์ตัวไหนก็ได้ในโลกจำลอง หรือคุยกับ ReportAgent

**การใช้งาน:** ระดับมหภาค (ห้องทดลองทดสอบนโยบายหรือการประชาสัมพันธ์แบบไร้ความเสี่ยง) และระดับจุลภาค (ความสร้างสรรค์เชิงบันเทิง เช่น พยากรณ์ตอนจบที่หายไปของวรรณกรรม *ความฝันในหอแดง*)

**เทคโนโลยีเบื้องหลัง:** สร้างบน OASIS (เครื่องยนต์จำลองสังคมของทีม CAMEL-AI), ใช้ Zep เก็บความทรงจำของเอเจนต์ และใช้ LLM ที่รองรับมาตรฐาน OpenAI ได้ทุกตัว (แนะนำ Qwen-plus) ได้รับการบ่มเพาะจาก Shanda Group

**ข้อควรระวัง:** ข้อมูลทั้งหมดนี้มาจาก README ของโปรเจกต์เอง — **ยังไม่มีข้อมูลความแม่นยำหรือการตรวจสอบที่เผยแพร่** จึงควรมองว่าคำกล่าวอ้างเหล่านี้เป็นเป้าหมายในอุดมคติ
