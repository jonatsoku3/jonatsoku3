<p align="center">
  <a href="https://github.com/piyanat012/wabpentest-final-project"><img width="100%" src="./art/capstone.svg" alt="jonatsoku3 · Full-stack developer | Wabpentest · Final-year team project with Python, FastAPI and Ollama"></a>
</p>

**[Wabpentest](https://github.com/piyanat012/wabpentest-final-project)** is my final-year project with [@piyanat012](https://github.com/piyanat012). We built a tool that explains web security findings in plain language. It masks sensitive details first and runs the AI model locally by default.

## Selected projects

I build web apps for Thai-speaking users. Two projects you can try here are [JOJO DEV TV](https://jojo-dev-tv.vercel.app/browse) for browsing live channels and [ChaiLai](https://v0-six-puce.vercel.app) for finding an available nail technician.

<p align="center">
  <a href="https://github.com/jonatsoku3/JOJODEV_TV"><img width="49%" src="./art/city-tv.svg" alt="JOJO DEV TV — Live channel guide with Next.js, TypeScript and HLS"></a>
  <a href="https://github.com/jonatsoku3/AI-Quality-Inspection"><img width="49%" src="./art/city-vision.svg" alt="AI Quality Inspection — Visual inspection prototype with Laravel, FastAPI and Python"></a>
</p>
<p align="center">
  <a href="https://github.com/jonatsoku3/youtubeplue"><img width="49%" src="./art/city-watch.svg" alt="WatchTogether — Synchronized playback with Node.js, Express and Socket.IO"></a>
  <a href="https://github.com/jonatsoku3/ChaiLai-Booking-System"><img width="49%" src="./art/city-booking.svg" alt="ChaiLai Nails and Spa — React booking app with a JavaScript scheduling sample"></a>
</p>
<p align="center">
  <a href="https://github.com/jonatsoku3/JobNextU"><img width="49%" src="./art/city-jobs.svg" alt="JobNextU — Android job board with Java and SQLite"></a>
  <a href="https://github.com/jonatsoku3/JONAT-Super-Clean"><img width="49%" src="./art/city-clean.svg" alt="JONAT Super Clean — Windows remote access inventory with PowerShell"></a>
</p>

<details>
<summary><strong>Explore the code · Design decisions and tests</strong></summary>

- **Web security** · For [Wabpentest](https://github.com/piyanat012/wabpentest-final-project), our team built a tool that masks sensitive details before a local language model explains the findings in plain language.
- **Streaming** · [Catalog caching](https://github.com/jonatsoku3/JOJODEV_TV/blob/main/src/lib/catalog.ts) keeps the last successful channel list available when an upstream request fails.
- **Computer vision** · [Integration tests](https://github.com/jonatsoku3/AI-Quality-Inspection/blob/main/tests/Feature/InspectionTest.php) check how Laravel handles the inspection service response. The demo uses synthetic part images.
- **Real-time video** · [Room events](https://github.com/jonatsoku3/youtubeplue/blob/19765fbfb82c93ccb4c78080c09e99fba145530a/server.js) transfer playback control to another viewer when the host disconnects.
- **Scheduling** · [Six booking tests](https://github.com/jonatsoku3/ChaiLai-Booking-System/blob/main/booking.test.mjs) cover availability, cancellations and deposits.
- **Android** · [JobNextU’s SQLite helper](https://github.com/jonatsoku3/JobNextU/blob/main/app/src/main/java/com/example/jobnextu/database/DBHelper.java) connects students, job listings and application decisions on one device.
- **Windows** · [JONAT’s controls](https://github.com/jonatsoku3/JONAT-Super-Clean#what-each-control-changes) separate inventory reports from actions that can disable remote access.

</details>

<details>
<summary><strong>อ่านเรื่องราวของทั้ง 7 โปรเจกต์เป็นภาษาไทย</strong></summary>

- **Wabpentest** โครงงานจบที่ผมทำร่วมกับ [@piyanat012](https://github.com/piyanat012) เราทำให้ผลตรวจความปลอดภัยเว็บอ่านง่ายขึ้น โดยปกปิดข้อมูลอ่อนไหวก่อนส่งให้ AI บนเครื่องช่วยอธิบาย
- **JOJO DEV TV** ค้นหาช่องทีวีสดตามประเทศและหมวดหมู่ พร้อมสลับไปใช้สัญญาณสำรองเมื่อมีให้เลือก
- **AI Quality Inspection** ทดลองตรวจชิ้นงานจากภาพจำลอง และดูตำแหน่งที่ระบบพบความผิดปกติ
- **WatchTogether** ดู YouTube และแชตกับเพื่อนในห้องเดียวกัน เมื่อเจ้าของห้องออก ผู้ชมคนถัดไปจะควบคุมวิดีโอต่อได้
- **ChaiLai** เลือกช่างตามเวลาว่างและคำนวณเงินมัดจำ มีตัวอย่างโค้ดและชุดทดสอบที่รันได้โดยไม่ต้องเชื่อมต่อข้อมูลลูกค้า
- **JobNextU** ลงประกาศ สมัครงาน และติดตามผลผ่านบัญชีทดลองสองบัญชีในเครื่อง Android เดียวกัน
- **JONAT Super Clean** ตรวจรายชื่อโปรแกรมรีโมตบน Windows และอ่านรายงานก่อนเลือกเปลี่ยนการตั้งค่า

</details>
