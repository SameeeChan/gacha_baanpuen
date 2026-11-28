# Privacy Policy — "บ้านเพื่อน" Bot (baanpeun_bot)

**Last updated:** 28 November 2026
**Public URL:** https://github.com/SameeeChan/gacha_baanpuen/blob/main/PRIVACY.md
**Applies to:** the Discord application "บ้านเพื่อน" / `baanpeun_bot` and its companion chat-activity module ("RunChat"), including all slash commands (`/points`, `/coins`, `/gacha`, `/gachaconfig`, `/airdrop`, `/leaderboard`, `/bonus`, `/reset`, `/adminlog`, `/ratewho`, `/addpoints`, `/setrate`, `/setpointset`, `/textpoin`).

> **ภาษาไทยอยู่ด้านล่าง** — [ไปที่ฉบับภาษาไทย](#ฉบับภาษาไทย)

---

## 1. Who we are

The bot is a private, community-run Discord bot operated by the owner of the Discord servers where it is installed (the "Operator"). It is not a public service and is not operated by Discord Inc.

Contact: open an issue at **https://github.com/SameeeChan/gacha_baanpuen/issues** — that is the fastest way to reach the Operator.

## 2. Scope

This policy covers the data the bot processes when it is installed in a Discord server and when members interact with its commands, voice channels and chat channels. It does not cover Discord's own processing of your data — see Discord's Privacy Policy for that.

## 3. Data we collect

| Category | What exactly | Where it comes from |
|---|---|---|
| Discord identifiers | your user ID, the server (guild) ID, and channel IDs | Discord API events and slash commands |
| Voice activity | total time spent in voice channels, join/leave/move timestamps, camera-on duration, per-channel voice totals | `VOICE_STATE_UPDATE` events |
| Economy | points, coin balance, gacha pulls, roles won through gacha, transfer history between members | your use of the bot's commands |
| Chat activity | number of messages, number of words, chat points, duplicate-message counter | `MESSAGE_CREATE` events in servers where chat scoring is enabled |
| Configuration | gacha role settings, airdrop settings, point rate, bonus multipliers, leaderboard message IDs, and the admin-log webhook URL that a server admin configures | server admins |
| Admin audit data | command name, the acting admin's user tag and ID, target user ID and amount/parameters, timestamp | use of admin-only commands |

We do **not** store your username, avatar, email, phone number, IP address or any payment information.

## 4. Message content — how it is handled

The bot requires Discord's **Message Content** privileged intent because two features need to read the text of a message:

1. **Chat scoring** — counting words and checking whether a message is a real sentence before awarding points.
2. **Keyword rewards** — checking whether a message contains a keyword or phrase configured by a server admin.

How the text is handled:

- It is processed **in memory, in real time**, only for the check described above.
- A short rolling window (about **5 minutes**) of recent messages per channel is kept in RAM **only** to detect spam / near-identical repeated messages. It is discarded automatically after that window and whenever the bot restarts.
- The text is **not** written to disk, **not** written to the database, **not** written to log files, and **not** shared with any third party.
- Only aggregate counters are stored: points, message count, word count, duplicate count.
- The bot never stores message attachments, embeds, links, reactions, or deleted-message archives, and never reads direct messages.

## 5. Data we do NOT collect

- Voice audio. The bot never joins voice channels and never records, listens to or stores audio.
- Presence, online status or rich-presence activities.
- Direct messages.
- Email addresses, phone numbers, IP addresses, or payment data.
- Browsing or activity outside Discord.

## 6. Why we use the data

- To run the points / coins / gacha / airdrop / leaderboard features members use.
- To calculate per-member voice and chat activity and display rankings inside the server.
- To prevent abuse: duplicate-message detection, rate limits, and preventing point farming.
- To let server admins audit administrative actions (who changed whose points/coins, and when).

We do not use the data for advertising, profiling, automated decision-making with legal effect, or sale.

## 7. Legal basis

We process this data on the basis of **consent and legitimate interest**: you choose to be a member of a server that installed the bot and to use its features, and the Operator has a legitimate interest in running and protecting the community. If you do not want your activity processed, do not use the bot's features (see section 10 for deletion).

## 8. Where the data is stored

- A JSON data file on the Operator's own server (points, voice time, message counts, settings, leaderboard IDs).
- A MongoDB Atlas database (gacha roles, coin balances, gacha pull counts, roles won).
- Discord itself, for anything the bot posts publicly (leaderboard messages, gacha and airdrop results, admin-log embeds).

Access is limited to the Operator. Data is transmitted to Discord's API over HTTPS; no data is stored on third-party analytics or advertising services.

## 9. Sharing

We do not sell or rent data. Data is shared only with:

- **Discord Inc.** — as the platform the bot runs on.
- **MongoDB Atlas** — as the database hosting provider.
- **The server's own admins** — through the bot's public messages and, if the admins configure an admin-log webhook, an audit embed sent to a channel the admins control.

## 10. Retention and deletion

- In-memory message text: about 5 minutes, then discarded.
- Points, voice time, coins, message/word counts: kept until deleted.
- Deletion options:
  - A server admin can run `/reset all`, `/reset user` or `/reset leaderboard` to erase statistics for the whole server or a specific member.
  - Any member can request deletion of their own data by contacting the Operator at the address above or opening an issue on the repository. We will delete the stored record within **30 days** and confirm when it is done.

## 11. Your rights

You may request access to, correction of, or deletion of the data stored about you, and you may object to the processing. Use the contact address above. Because the bot identifies you only by your Discord user ID and stores no contact details, we may ask you to confirm the request from the same Discord account.

## 12. Children

The bot is available only to users who meet Discord's minimum age requirement (13+, or higher where local law requires). We do not knowingly collect data from anyone below that age; contact us and we will delete it.

## 13. Changes

We may update this policy when the bot's features change. The "Last updated" date at the top will change, and material changes will be announced in the server where the bot is installed. Continuing to use the bot after a change means you accept the updated policy.

## 14. Contact

Open an issue at **https://github.com/SameeeChan/gacha_baanpuen/issues** — or reopen this policy at **https://github.com/SameeeChan/gacha_baanpuen/blob/main/PRIVACY.md**.

---

## ฉบับภาษาไทย

**ปรับปรุงล่าสุด:** 28 พฤศจิกายน 2026
**ลิงก์สาธารณะ:** https://github.com/SameeeChan/gacha_baanpuen/blob/main/PRIVACY.md

### 1. ขอบเขต
นโยบายนี้ใช้กับบอท Discord ชื่อ "บ้านเพื่อน" (`baanpeun_bot`) และโมดูลให้คะแนนแชท ("RunChat") ซึ่งติดตั้งและดูแลโดยเจ้าของเซิร์ฟเวอร์ที่ติดตั้งบอท (ต่อไปนี้เรียกว่า "ผู้ดูแล") ไม่ใช่บริการของ Discord Inc.

### 2. ข้อมูลที่เก็บ
- **รหัสผู้ใช้ Discord, รหัสเซิร์ฟเวอร์, รหัสช่อง** — จาก event ของ Discord และคำสั่ง slash
- **กิจกรรมห้องเสียง** — เวลารวมที่อยู่ในห้องเสียง, เวลาเข้า/ออก/ย้าย, เวลาที่เปิดกล้อง, สถิติรายห้อง
- **ระบบเศรษฐกิจ** — แต้ม, เหรียญ, จำนวนครั้งที่สุ่มกาชา, ยศที่ได้, ประวัติการโอนเหรียญ
- **กิจกรรมแชท** — จำนวนข้อความ, จำนวนคำ, คะแนนแชท, จำนวนครั้งที่ส่งข้อความซ้ำ
- **การตั้งค่า** — ตั้งค่ากาชา/airdrop, อัตราแต้ม, ตัวคูณโบนัส, URL ของ webhook ที่แอดมินตั้งเอง
- **บันทึกการใช้งานคำสั่งแอดมิน** — ชื่อคำสั่ง, ผู้ใช้ที่สั่ง, เป้าหมาย, จำนวน, เวลา

เรา **ไม่เก็บ** ชื่อผู้ใช้ รูปโปรไฟล์ อีเมล เบอร์โทร IP หรือข้อมูลการชำระเงิน

### 3. เนื้อหาข้อความ
บอทต้องใช้สิทธิ์ **Message Content** เพื่อ (1) นับคำและตรวจว่าเป็นประโยจจริงก่อนให้คะแนน และ (2) ตรวจว่าข้อความมีคำ/วลีที่แอดมินตั้งไว้หรือไม่

- ประมวลผล **ในหน่วยความจำแบบเรียลไทม์** เท่านั้น
- เก็บข้อความล่าสุดไว้ใน RAM ประมาณ **5 นาที** ต่อช่อง เพื่อตรวจจับสแปม/ข้อความซ้ำ แล้วลบทิ้งอัตโนมัติ (และหายเมื่อบอทรีสตาร์ท)
- **ไม่บันทึกลงดิสก์ ไม่ลงฐานข้อมูล ไม่เขียน log และไม่ส่งต่อให้บุคคลที่สาม**
- เก็บเฉพาะตัวเลขสรุป: แต้ม จำนวนข้อความ จำนวนคำ จำนวนครั้งที่ซ้ำ
- ไม่อ่านข้อความส่วนตัว (DM) และไม่เก็บไฟล์แนบ ลิงก์ รีแอ็กชัน หรือข้อความที่ถูกลบ

### 4. ข้อมูลที่ไม่เก็บ
เสียงในห้องเสียง (บอทไม่เคยเข้าห้องเสียงและไม่บันทึกเสียง), สถานะ presence/กิจกรรม, ข้อความ DM, อีเมล/เบอร์โทร/IP, ข้อมูลการเงิน

### 5. วัตถุประสงค์
เพื่อให้ระบบแต้ม/เหรียญ/กาชา/airdrop/กระดานอันดับทำงาน, คำนวณกิจกรรมและแสดงอันดับในเซิร์ฟเวอร์, ป้องกันการปั๊มแต้ม/สแปม และให้แอดมินตรวจสอบการใช้งานคำสั่งได้ เราไม่ใช้ข้อมูลเพื่อโฆษณา ขาย หรือทำ profiling

### 6. ที่เก็บข้อมูล
ไฟล์ JSON บนเซิร์ฟเวอร์ของผู้ดูแล และฐานข้อมูล MongoDB Atlas (กาชา/เหรียญ) เข้าถึงได้เฉพาะผู้ดูแล ส่งข้อมูลผ่าน HTTPS ไปยัง Discord API เท่านั้น

### 7. การเปิดเผยข้อมูล
ไม่ขาย/ไม่ให้เช่าข้อมูล เปิดเผยเท่าที่จำเป็นต่อ Discord (แพลตฟอร์ม), MongoDB Atlas (ผู้ให้บริการฐานข้อมูล) และแอดมินของเซิร์ฟเวอร์ผ่านข้อความที่บอทโพสต์หรือ webhook ที่แอดมินตั้งเอง

### 8. ระยะเวลาเก็บและการลบ
- ข้อความในหน่วยความจำ: ~5 นาที
- แต้ม/เวลาเสียง/เหรียญ/จำนวนข้อความ: เก็บจนกว่าจะลบ
- แอดมินลบได้ด้วย `/reset all`, `/reset user`, `/reset leaderboard`
- เจ้าของข้อมูลขอลบได้ทางอีเมล/issue ด้านบน ดำเนินการภายใน **30 วัน**

### 9. สิทธิของเจ้าของข้อมูล
ขอเข้าถึง แก้ไข ลบ หรือคัดค้านการประมวลผลได้ผ่านช่องทางติดต่อด้านบน (อาจต้องยืนยันจากบัญชี Discord เดียวกัน)

### 10. ผู้ใช้ที่อายุต่ำกว่าเกณฑ์
บอทให้บริการเฉพาะผู้ใช้ที่ผ่านเกณฑ์อายุขั้นต่ำของ Discord (13 ปีขึ้นไป หรือมากกว่าตามกฎหมายท้องถิ่น)

### 11. การเปลี่ยนแปลง
อาจปรับปรุงนโยบายนี้เมื่อฟีเจอร์เปลี่ยน โดยจะแก้ไขวันที่ "ปรับปรุงล่าสุด" และประกาศในเซิร์ฟเวอร์ที่ติดตั้งบอท

### 12. ติดต่อ
เปิด issue ที่ **https://github.com/SameeeChan/gacha_baanpuen/issues** หรืออ่านนโยบายนี้อีกครั้งที่ **https://github.com/SameeeChan/gacha_baanpuen/blob/main/PRIVACY.md**
