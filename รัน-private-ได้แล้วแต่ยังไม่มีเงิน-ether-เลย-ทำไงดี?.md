# รัน private ได้แล้วแต่ยังไม่มีเหรียญเลย ทำไงดี?

1. หลังจากรัน ethereum private แล้วเข้าสู่ console และโปรแกรมแสดง `>`
2. ใช้คำสั่ง `eth.accounts` เพื่อดู account ที่มีอยู่ในระบบ ซึ่งเริ่มแรกจะยังไม่มี account อยู่เลย
```geth
> eth.accounts
[]
```
3. สร้าง account สำหรับเป็น mainaccount ด้วยคำสั่ง `personal.newAccount('passpharse')`
```geth
> personal.newAccount('passpharse')
"0x20df602a3935a7561c50997fd70c5a1cd42cfa4b"
```
**passpharse และ ไฟล์ที่อยู่ใน ./data/geth/keystore ซึ่งจะเป็นคู่กัน ให้เก็บไว้ให้ดีครับ เพราะถ้าหายแปลว่าจะไม่สามารถมองเห็น account นั้นได้อีก
4. แสดงรายชื่อ account อีกครั้งจะเป็นรายการ account ที่เพิ่งสร้างใหม่
```geth
> eth.accounts
["0x20df602a3935a7561c50997fd70c5a1cd42cfa4b"]
```
5. ถึงตรงนี้สามารถสั่งให้ ethereum ขุดเหรียญได้แล้วครับ
```geth
>miner.start(); //ขุดเหรียญด้วย cpu ทุก core ที่มี
>miner.start(2); //ขุดเหรียญด้วย cpu 2 core
>miner.stop(); //สั่งหยุดการขุดเหรียญ
```
6. คำสั่งอื่นๆที่เกี่ยวข้องกับเรื่องของการขุด
```geth
>miner.getHashRate(); //แสดงความเร็วของการขุดเหรียญ ณ เวลานั้นๆ
100252
```