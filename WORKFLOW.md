# 🔄 Pro Workflow Cheatsheet

> นิสัยมือโปรที่ฝึกทุกสัปดาห์ใน Q1 — **ห้าม commit ตรงเข้า `main`** (branch protection บังคับให้ผ่าน PR)

## วงจร 1 งาน (branch → commit → PR → review → merge)

```bash
# 1. แตก branch จาก main ที่ล่าสุด
git switch main && git pull
git switch -c <type>/<short-desc>      # เช่น feat/benchmark-search

# 2. ทำงาน + commit แบบ conventional commits
git add -A
git commit -m "feat: เพิ่มสคริปต์ benchmark linear vs Set.has"

# 3. push + เปิด PR
git push -u origin HEAD
gh pr create --fill                    # หรือใส่ --title / --body เอง

# 4. self-review: อ่าน diff ตัวเองใน PR เหมือนรีวิวคนอื่น (หา bug/ชื่อตัวแปร/edge case)
gh pr diff
gh pr view --web                       # คอมเมนต์จุดที่อยากปรับ

# 5. merge (squash — repo นี้บังคับ linear history) + ลบ branch
gh pr merge --squash --delete-branch

# 6. กลับ main sync
git switch main && git pull
```

## Conventional Commits — prefix ที่ใช้บ่อย
| prefix | ใช้ตอน |
|---|---|
| `feat:` | ฟีเจอร์/ของใหม่ |
| `fix:` | แก้บั๊ก |
| `docs:` | เอกสาร (README, notes, log) |
| `chore:` | งานจิปาถะ (scaffold, config, deps) |
| `refactor:` | ปรับโครงโค้ดโดยพฤติกรรมเท่าเดิม |
| `test:` | เพิ่ม/แก้ test |

## กฎ branch protection ของ repo นี้
- ✅ ต้องเปิด PR ก่อน merge เข้า `main` (commit ตรงถูกปฏิเสธ)
- ✅ Linear history — merge ได้เฉพาะ **squash** หรือ **rebase** (ไม่มี merge commit)
- 🚫 ห้าม force-push / ลบ `main`

> 🎯 เป้าหมายการฝึก: ให้ flow นี้เป็นกล้ามเนื้อ — ทุก deliverable รายสัปดาห์เดินผ่าน PR เสมอ
