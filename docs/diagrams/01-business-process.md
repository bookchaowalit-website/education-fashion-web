# 01 — Business process (As-Is / To-Be)

education-fashion-web คือหน้า lookbook แบบบรรณาธิการที่ทำงานฝั่ง browser เท่านั้น แสดง look study 4 ชุดที่เขียนเองในโค้ด ให้ผู้เยี่ยมชม portfolio กรองตาม silhouette และเห็นบันทึกของทุก look ที่ผ่านตัวกรองบนการ์ดทันที ไม่มี API, ที่เก็บข้อมูล หรือการขายสินค้า

Last reviewed: 2026-11-28 · commit `e07bf4a`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  OWNER["owner แก้ lib/lookbook.ts (4 look)"] --> MAIN["push main"]
  MAIN --> CI["GitHub Actions CI (ไม่มีขั้น deploy)"]
  MAIN -.->|"push ไม่ deploy (PRODUCT.md: ไม่มี Git link) [ต้องยืนยัน สถานะปัจจุบัน]"| NOAUTO["ไม่มี deploy อัตโนมัติ"]
  CLIDEP["coordinator สั่ง Vercel CLI deploy แยกต่างหาก"] --> PROD["production fashion.bookchaowalit.com"]
  VISITOR["ผู้เยี่ยมชม เปิด /"] --> SHEET["contact sheet จาก looks ใน lib/lookbook.ts"]
  SHEET --> FILTER["กรอง silhouette: all / sculptural / longline / fluid / tailored"]
  FILTER --> CARDS["การ์ดทุก look ที่ผ่านตัวกรอง แสดง note, mood, texture, swatch 3 สี (CSS) ทันที ไม่ต้องเลือก"]
  FILTER -->|"ไม่มี look ตรง"| NONE["No looks in this silhouette + ปุ่ม Show all looks"]
  FOOT["footer ลิงก์ More projects"] --> HUB["https://bookchaowalit.com/ โดยตรง"]
  OLDURL["คำขอ URL เดิม /more-projects"] -->|"308 redirect ถาวร"| HUB
  SHEET -->|"error ฝั่ง browser/server"| SENTRY["Sentry ถ้ามี DSN: ตัด request/user/breadcrumbs/extra ก่อนส่ง (errors only)"]
```

Sources: `lib/lookbook.ts`, `components/lookbook-view.tsx`, `components/reader-shell.tsx`, `app/page.tsx`, `lib/sentry.ts`, `next.config.ts`, `PRODUCT.md`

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
