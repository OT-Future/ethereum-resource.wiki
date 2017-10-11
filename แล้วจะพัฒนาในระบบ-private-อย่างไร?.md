# แล้วจะพัฒนาในระบบ private อย่างไร?

## วิธีการสร้าง ethereum สำหรับการใช้งานแบบ private

1. ดาวโหลดและติดตั้งโปรแกรม geth
2. เนื่องจากเราต้องการสร้าง private net ที่ไม่อยู๋ใน ethereum จริง เราจึงต้องสร้าง config ใหม่สำหรับ chain ของเรา
3. สร้างไฟล์ genesis.json ซึ่งเป็นไฟล์สำหรับการสร้าง private chain
```json
{
  "config": {
    "chainId": 12,
    "homesteadBlock": 1150000,
    "eip155Block": 2675000,
    "eip158Block": 2675000
  },
  "alloc": {},
  "coinbase": "0x0000000000000000000000000000000000000001",
  "difficulty": "0x002000",
  "extraData": "",
  "gasLimit": "0x2fefd8",
  "nonce": "0x0000000000000042",
  "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "timestamp": "0x00"
}
```
4. รันคำสั่งสำหรับการตั้งต้นสร้าง private data ด้วย
```command
geth --datadir ./pk/data init ./pk/github/genesis.json
```
_คำอธิบาย_
* `--datadir ./pk/data` เป็นการกำหนดให้ใช้โฟลเดอร์ที่ระบุไว้ในการเก็บ/อ่านข้อมูล
* `init` สำหรับสั่งให้สร้าง data
* `./pk/genesis.json` กำหนดให้สร้าง data ด้วยไฟล์ genesis.json ตามตำแหน่งที่ระบุไว้
5. เมื่อสร้าง data เสร็จเรียบร้อยแล้วให้ ก็สามารถสั่งรันเพื่อเข้าใช้งาน ethereum ในแบบ private ได้แล้ว
```command
geth --datadir ./pk/data console
INFO [10-11|23:20:13] Starting peer-to-peer node               instance=Geth/v1.7.1-stable-05101641/windows-amd64/go1.9
INFO [10-11|23:20:13] Allocated cache and file handles         database=D:\\ethereum\\pk\\data\\geth\\chaindata cache=128 handles=1024
INFO [10-11|23:20:14] Initialised chain configuration          config="{ChainID: 12 Homestead: 1150000 DAO: <nil> DAOSupport: false EIP150: <nil> EIP155: 2675000 EIP158: 2675000 Byzantium: <nil> Engine: unknown}"
INFO [10-11|23:20:14] Disk storage enabled for ethash caches   dir=D:\\ethereum\\pk\\data\\geth\\ethash count=3
INFO [10-11|23:20:14] Disk storage enabled for ethash DAGs     dir="C:\\Users\\Phisit Kannasut\\AppData\\Ethash" count=2
INFO [10-11|23:20:14] Initialising Ethereum protocol           versions="[63 62]" network=1
INFO [10-11|23:20:14] Loaded most recent local header          number=0 hash=612506…04f8b1 td=8192
INFO [10-11|23:20:14] Loaded most recent local full block      number=0 hash=612506…04f8b1 td=8192
INFO [10-11|23:20:14] Loaded most recent local fast block      number=0 hash=612506…04f8b1 td=8192
INFO [10-11|23:20:14] Loaded local transaction journal         transactions=0 dropped=0
INFO [10-11|23:20:14] Regenerated local transaction journal    transactions=0 accounts=0
INFO [10-11|23:20:14] Starting P2P networking
INFO [10-11|23:20:16] Mapped network port                      proto=udp extport=30303 intport=30303 interface="UPNP IGDv1-IP1"
INFO [10-11|23:20:16] UDP listener up                          self=enode://baf33937537f412dba3691df6a87b3f273eacd1822898f4a11fd9f3751d4f5a86967755364591d58e589d6b46e207b7bf9933654c795bf43818515edbbfb160a@100.98.209.117:30303
INFO [10-11|23:20:16] RLPx listener up                         self=enode://baf33937537f412dba3691df6a87b3f273eacd1822898f4a11fd9f3751d4f5a86967755364591d58e589d6b46e207b7bf9933654c795bf43818515edbbfb160a@100.98.209.117:30303
INFO [10-11|23:20:16] IPC endpoint opened: \\.\pipe\geth.ipc
INFO [10-11|23:20:16] Mapped network port                      proto=tcp extport=30303 intport=30303 interface="UPNP IGDv1-IP1"
Welcome to the Geth JavaScript console!

instance: Geth/v1.7.1-stable-05101641/windows-amd64/go1.9
coinbase: 0x20df602a3935a7561c50997fd70c5a1cd42cfa4b
at block: 0 (Thu, 01 Jan 1970 07:00:00 +07)
 datadir: D:\ethereum\pk\data
 modules: admin:1.0 debug:1.0 eth:1.0 miner:1.0 net:1.0 personal:1.0 rpc:1.0 txpool:1.0 web3:1.0

>
```