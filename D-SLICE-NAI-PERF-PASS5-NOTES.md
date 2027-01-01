# D-Slice-NAI — รอบที่ 5 (Lean + Scale Counters + Freeplay Instant)

ต่อยอดจาก Round 4 (`D-SLICE-NAI-PERF-ANDROID-NOTES.md`)
ยังคงคงแบรนด์ D-Slice ทุกประการ และคงฟีเจอร์ NAI ที่เพิ่มมาก่อนหน้านี้ทั้งหมด

## คำขอรอบนี้ → สิ่งที่ทำ

| คำขอ | การนำไปทำ |
|---|---|
| ปรับซอร์สให้เอนจินเร็ว/เบาที่สุดเท่าที่ทำได้ ตัดของไม่จำเป็นออก | ลบลูป "D-Slice Song Loader" ที่ไม่ทำงานแล้ว + overlay loader + ตัวแปร/import ที่เหลือจากลูป; hoist ค่า `onekey` ออกจากลูปโน้ต; ข้ามการนับโน้ตแบบเดิน array ทั้งหมดเมื่อปิด `showChartStats` |
| คงฟีเจอร์ใหม่ที่เพิ่มมาไว้ ไม่แตะ Discord | `backend/Discord.hx` ไม่ถูกแก้ไขเลย; Fake RAM, Graphics/Rendering options, native Android render hook, cache parse, GC window ยังอยู่ครบ |
| เพิ่มเพดานการโหลดโน้ตจากระดับ ~ล้าน เป็นระดับควินทิลเลียน | ตัวนับ telemetry (`noteCount / sectionCount / sustainCount`, `countNotes`, `recordParse/recordBuild`, formatter) เปลี่ยนจาก `Int` (เพดาน 2.1 พันล้าน) เป็น `Float` (Float64/รองรับถึง ~1.8e308); ลบค่าคงที่เพดาน `HARD_CAP_NOTES = 20,000,000` ที่ไม่ถูกใช้งาน |
| Freeplay ข้ามโหลดเพลงพื้นหลัง เข้าเมนูทันที | สร้างรายชื่อเพลงแบบ synchronous ใน `create()`; ลบลูป loader ทีละเฟรม; โหลด chart/inst/vocals เฉพาะตอนกด preview (SPACE) หรือเริ่มเพลง (ACCEPT) เท่านั้น |

## ความจริงเรื่องตัวเลขระดับควินทิลเลียน (อ่านก่อน)

- `Float64` รองรับค่าตัวเลขแสดงผลระดับควินทิลเลียน (`10^20`) ได้โดยไม่ล้น 32-bit
- แต่ **วัตถุโน้ตจริง (`Note`/`CastNote` แต่ละตัว) ยังถูกจำกัดด้วย RAM จริง** เครื่องหนึ่งเก็บวัตถุโน้ตจริงไม่ได้ถึง `10^20` ตัว
- เลขระดับควินทิลเลียนในสถิติจึงเป็นค่าที่ตัวนับ/procedural counter แสดงผลได้สเกลนั้น ส่วนโน้ตที่อยู่ในหน่วยความจำจริงยังคือชาร์ตขนาดที่ RAM รับไหว
- อาเรย์จริง `unspawnNotes` ยังจองตามจำนวนโน้ตจริงในไฟล์ชาร์ต (pre-sized, `resize(totalNoteCnt)`) — ไม่มีการจองหน่วยความจำลอยๆ ตัวเลขสถิติ

## ไฟล์ที่แก้

- `source/backend/ChartStats.hx` — counters เป็น Float64; ลบ `MIN_NOTES`/`HARD_CAP_NOTES`; `countNotes/recordParse/recordBuild/fmtInt` รับ Float
- `source/backend/Song.hx` — นับโน้ตทั้ง sections เฉพาะเมื่อ `showChartStats` เปิด; section count + timing บันทึกเสมอ
- `source/states/PlayState.hx` — counters build เป็น Float; hoist `onekey` settings ออกลูป; `resize(Std.int(notes))` แบบชัดเจน
- `source/states/FreeplayState.hx` — ลบ blocking song-loader loop/overlay/ตัวแปรที่ไม่ใช้; ไม่ preload chart พื้นหลัง

## สิ่งที่ไม่แตะ

- `source/backend/Discord.hx` — ปล่อยไว้ตามเดิมทุกบรรทัด
- ฟีเจอร์ NAI เดิม: Fake RAM toggle, Graphics Performance options, native Android song-render hook, `chartCache`, `disableGC` build window, `bulk skipping` option
- `mikolka/` compatibility layer และ vslice freeplay เป็นทางเลือกทางเดินแยก ไม่ยุ่ง

## หมายเหตุการ build

- รอบนี้ไม่มี `.hxml` ใน repo; build ผ่าน lime เดิม (`sh setup/unix.sh` / `haxelib run lime build desktop -release`, Android: `sh setup/mobile.sh` แล้ว `lime build android -release`)
- เครื่องที่ใช้ตรวจรอบนี้ไม่มี Haxe toolchain จึงตรวจแบบ static diff; ควรรัน build จริงหนึ่งครั้งก่อนแพ็กปล่อย
