# dev-growth-q1

Repo ฝึกจริงของ **Q1 (มิ.ย.–ส.ค. 2026)** ตามแผน [YEAR-1-PLAN.md](../improve-development-skills/YEAR-1-PLAN.md)

> 🎯 **ธีม Q1:** Reset Fundamentals + Pro Workflow + First contact กับ LLM API
> Green squares = หลักฐานว่าได้ลงมือจริง (ship-or-it-didn't-happen)

## เป้าไตรมาส
1. Workflow มือโปรครบ — Git trunk-based + conventional commits + PR + Claude Code/Cursor ทุกวัน
2. อธิบาย fundamentals ได้จริง — Big-O, HTTP/TCP/DNS, DB index/transaction/N+1
3. เรียก LLM API เป็น — prompt, structured output, streaming, retry, token/cost
4. **Ship CLI tool `llm-notes`** + blog ≥3 + DSA ~26-30 ข้อ

## โครงสร้าง repo
| โฟลเดอร์/ไฟล์ | ใช้ทำอะไร |
|---|---|
| `dsa/` | 1 ไฟล์/โจทย์ — โจทย์ย่อ + โซลูชัน TS + Big-O + คำอธิบาย 3-5 บรรทัด |
| `notes/` | โน้ตความเข้าใจ (diagram lifecycle, EXPLAIN ANALYZE, cheat sheet ฯลฯ) |
| `scripts/` | สคริปต์ทดลอง (benchmark, http-explorer ฯลฯ) |
| `weekly-log/` | weekly log รายสัปดาห์ (ดู `weekly-log/README.md`) |
| `ai-journal.md` | โน้ต AI-assisted dev รายวัน — AI ทำดี/พลาดอะไร |
| `prompt-library.md` | prompt ที่ใช้แล้วเวิร์ก เก็บไว้ reuse |
| `blog-backlog.md` | idea → drafting → published (track เทียบเป้า ≥3/ไตรมาส) |
| `reading-log.md` | Sunday reading — วันที่ + แหล่ง + bullet + 1 actionable |

## กฎเหล็ก (ย่อ — เต็มที่ [TRACKING.md](../improve-development-skills/TRACKING.md))
1. Ship-or-it-didn't-happen — ทุกสัปดาห์ต้องมี deliverable checkable
2. เรียน 20% / สร้าง 80% — anti-tutorial-hell
3. No-zero-day บน AI thread — แตะ Claude Code/Cursor ทุกวันทำงาน + จดโน้ต
4. เคารพ time-box ~10 ชม./สัปดาห์ (เพดาน ~11)
5. Understanding-first — อธิบาย approach + Big-O ด้วยคำพูดตัวเองได้ก่อนนับว่าผ่าน

## ✅ Exit Criteria Q1
- [ ] เรียก LLM API จากศูนย์ได้เอง + อธิบาย token/cost ได้
- [ ] ship `llm-notes` สาธารณะ (structured output, streaming, retry, token+cost, test, CI เขียว)
- [ ] workflow มือโปรเป็นนิสัย (branch→conventional commit→PR→self-review→merge, CI gate)
- [ ] อธิบาย fundamentals ได้จริง (Big-O / HTTP lifecycle / DB index+N+1 พร้อมตัวเลขทดลอง)
- [ ] blog ≥3 + weekly-log ครบ 13 สัปดาห์
- [ ] DSA ~26-30 ข้อ understanding-first + cheat sheet + Anki
