# Rungroj Fleet Backup Guard (`rungroj.app`)
My-app 1nce 



## สถาปัตยกรรมระบบ (System Architecture)
1. **Edge Hardware (ในรถ):** บอร์ด `LILYGO T-SIM7000G` + ซิม `1NCE` (`iot.1nce.net`) + แบตสำรอง `18650` + บันทึกพิกัดลง `LittleFS` เมื่ออับสัญญาณหรือโดน Jammer
2. **Edge Ingress (Cloudflare Zero Trust):**
   - `gps.rungroj.app` (HTTP Port 80, ปิด Always Use HTTPS) -> Tunnel -> `traccar:5055` (OsmAnd Protocol)
   - `track.rungroj.app` (HTTPS + Cloudflare Access Email OTP) -> Tunnel -> `traccar:8082` (Web UI & App)
3. **Core Server & Alert Engine:**
   - **Traccar:** รับพิกัด เก็บประวัติเส้นทาง ตีกรอบ Geofence และส่ง Webhook เมื่อเกิดเหตุฉุกเฉิน
   - **Rust Webhook Service (`axum`):** รับ Event (`powerCut`, `geofenceExit`, `deviceOffline`) แล้วยิงแจ้งเตือนเข้า **LINE Official Account (LINE Messaging API)** ของทางร้านทันที

## ขั้นตอนการตั้งค่า Cloudflare (`rungroj.app`) ทีละขั้น
1. **สร้าง Tunnel:**
   - เข้าหน้า [Cloudflare Zero Trust](https://cloudflare.com) > **Networks** > **Tunnels** > **Create a tunnel** (เลือก Cloudflared)
   - ตั้งชื่อ Tunnel เช่น `rungroj-fleet` และคัดลอกค่า `TUNNEL_TOKEN` ไปใส่ในไฟล์ `.env`
2. **ผูก Public Hostnames ใน Tunnel:**
   - **เส้นทางรับพิกัดจากรถ:** Subdomain: `gps` | Domain: `rungroj.app` | Type: `HTTP` | URL: `traccar:5055`
   - **เส้นทางดูแผนที่ร้าน:** Subdomain: `track` | Domain: `rungroj.app` | Type: `HTTP` | URL: `traccar:8082`
3. **ปิดบังคับ HTTPS เฉพาะจุดรับพิกัด (สำคัญมากสำหรับซิม 1NCE):**
   - ไปที่เมนู **Rules** > **Configuration Rules** ในโดเมน `rungroj.app`
   - สร้างกฎ: หาก `Hostname` equals `gps.rungroj.app` -> ตั้งค่า **Automatic HTTPS Rewrites: Off** และในหน้า **SSL/TLS > Edge Certificates** ให้ปิด **Always Use HTTPS** (เพื่อให้ ESP32 ยิงพอร์ต 80 ตรงได้โดยไม่โดน Redirect 301 และไม่เปลืองโควต้าเน็ต 500MB)
4. **ตั้งค่า OTP ล็อกอินหน้าดูแผนที่ (`track.rungroj.app`):**
   - เข้า **Zero Trust** > **Access** > **Applications** > **Add an application** > เลือก **Self-hosted**
   - Application domain: `track.rungroj.app`
   - สร้าง Policy: Action = `Allow` | Include -> **Emails** -> ใส่อีเมลของเจ้าของร้านและพนักงานที่ได้รับอนุญาต (ระบบจะส่งรหัส PIN 6 หลักเข้าอีเมลอัตโนมัติ ไม่ต้องเขียนระบบล็อกอินเอง)

## การเริ่มต้นรันระบบ (Quick Start)
```bash
# 1. สร้างไฟล์ .env
cat <<EOF > .env
TUNNEL_TOKEN=ใส่_CLOUDFLARE_TUNNEL_TOKEN_ที่นี่
LINE_CHANNEL_ACCESS_TOKEN=ใส่_TOKEN_ของ_LINE_OA_ทางร้านที่นี่
LINE_GROUP_OR_USER_ID=ใส่_USER_ID_หรือ_GROUP_ID_ที่จะรับแจ้งเตือน
EOF

# 2. สั่งรัน Docker Compose
docker compose up -d
```
