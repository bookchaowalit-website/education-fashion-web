# 01 — Business process (As-Is / To-Be)

education-fashion-web คือหน้า lookbook แบบบรรณาธิการที่ทำงานฝั่ง browser เท่านั้น แสดง look study 4 ชุดที่เขียนเองในโค้ด ให้ผู้เยี่ยมชม portfolio กรองตาม silhouette และเปิดอ่านบันทึกของแต่ละ look ไม่มี API, ที่เก็บข้อมูล หรือการขายสินค้า

Last reviewed: 2026-11-28 · commit `e07bf4a`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  OWNER["owner แก้ lib/lookbook.ts (4 look)"] --> MAIN["push main + CI"]
  MAIN --> DEPLOY["Vercel deploy [ต้องยืนยัน: PRODUCT.md ว่า CLI, ไม่มี Git link]"]
  VISITOR["ผู้เยี่ยมชม เปิด /"] --> SHEET["contact sheet จาก looks ใน lib/lookbook.ts"]
  SHEET --> FILTER["กรอง silhouette: all / sculptural / longline / fluid / tailored"]
  FILTER --> PICK["pickSelected: look ที่เปิดอยู่ถูกกรองออก = เปิด look แรกที่เห็น"]
  SHEET --> SELECT["เลือก look เพื่อเปิดบันทึก"]
  PICK --> DETAIL["แสดง mood, texture, note, swatch 3 สี (CSS)"]
  SELECT --> DETAIL
  DETAIL --> NEXT["Next study: เดินเฉพาะ look ที่เห็น แล้ววนกลับ"]
  NEXT --> DETAIL
  VISITOR --> MORE["/more-projects : redirect ถาวรไป bookchaowalit.com"]
  SHEET -->|"error ฝั่ง browser/server"| SENTRY["Sentry (errors only, scrub PII) ถ้ามี DSN"]
```

Sources: `lib/lookbook.ts`, `components/lookbook-view.tsx`, `app/page.tsx`, `lib/sentry.ts`, `next.config.ts`, `PRODUCT.md`

หมายเหตุจากโค้ด: สถานะทั้งหมดอยู่ใน `useState` ไม่มี storage และไม่มี API route; สถานะ deploy ตรวจจากโค้ดไม่ได้ [ต้องยืนยัน]

## To-Be (`PRODUCT.md` §Live URL and deploy state)

```mermaid
flowchart LR
  OWNER["owner แก้ lib/lookbook.ts"] --> MAIN["push main + CI"]
  MAIN --> DEPLOY["Vercel Git deploy จาก repo นี้ (push = deploy)"]
  DEPLOY --> SITE["fashion.bookchaowalit.com รุ่นล่าสุด"]
```

Sources: `PRODUCT.md` (owner action D9: connect Vercel Git to this repository)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel project ไม่มี Git link, deploy ด้วย CLI (ณ 2026-10-23) → เชื่อม Vercel Git กับ repo นี้ | decide | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9) [ต้องยืนยัน: สถานะปัจจุบัน] |

## Open questions

- Vercel project `bookchaowalit-fashion-frontend` มี Git link แล้วหรือยัง
