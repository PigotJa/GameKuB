# GameKuB

## 📌 **ขั้นตอนการอัปโหลด GitHub แบบง่ายๆ:**

### วิธีที่ 1: ใช้ GitHub Desktop (ง่ายที่สุด)
1. ดาวน์โหลด GitHub Desktop
2. สร้าง New Repository ชื่อ "GameKuB"
3. ลากโฟลเดอร์ GameKuB ไปวาง
4. กด Commit to main
5. กด Push origin

### วิธีที่ 2: ใช้ Command Line
```bash
# 1. เปิด Command Prompt หรือ Terminal
cd Desktop/GameKuB

# 2. เริ่มต้น git
git init

# 3. เพิ่มไฟล์ทั้งหมด
git add .

# 4. Commit
git commit -m "First commit - GameKuB PWA"

# 5. เชื่อมต่อกับ GitHub
git remote add origin https://github.com/yourusername/GameKuB.git

# 6. อัปโหลด
git push -u origin main
