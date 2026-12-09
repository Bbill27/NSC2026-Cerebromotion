# CerebroMotion: AI Hand Rehabilitation for Stroke Recovery (NSC 2026)

**NSC Medical Suite** is an AI-powered hand rehabilitation system for stroke patients. A normal webcam tracks the patient's hand while they do rehab exercises. The app counts reps, watches for fatigue, adjusts difficulty, and saves each session so a doctor can review progress.

Submitted to the **National Software Contest (NSC 2026)**.

---

## ⬇️ Download (Windows installer)

**[Download NSCMedicalSuite_Setup.exe from Google Drive](https://drive.google.com/file/d/13cJJREbfQCYJE9hNPWmiwMs3Mf_yrDKz/view?usp=drive_link)** (~436 MB)

The installer is too large for GitHub (100 MB file limit), so it is hosted on Google Drive.

**Install:**
1. Download `NSCMedicalSuite_Setup.exe` from the link above.
2. Run it and follow the setup wizard. If Windows SmartScreen warns you, click *More info → Run anyway*.
3. Open **NSC Medical Suite** from the Start menu or desktop shortcut.
4. Make sure a webcam is connected.

---

## Main Functions

### 🖐️ 1. AI hand tracking (camera-based)
- Uses **MediaPipe** hand-landmark detection with **OpenCV** to track finger and hand movement in real time from a normal webcam. No sensors or gloves needed.
- **Camera brightness enhancement** keeps tracking reliable in dim rooms.

### 🔢 2. Exercise and rep counting
- Guides the patient through hand rehabilitation exercises.
- Counts each correct repetition automatically from the tracked hand pose.

### 😮‍💨 3. Fatigue detection
- Detects when the patient's movement quality drops during an exercise, a sign of fatigue.
- Uses per-exercise state mapping, so each exercise is judged by its own movement pattern.

### 📈 4. Adaptive difficulty
- Difficulty changes automatically based on the patient's performance.
- Based on the **ACSM "2-for-2" progression rule** (ACSM, 2009; Haff & Triplett, 2015): when the patient can do 2 more reps than the target in the last set for 2 sessions in a row, the load goes up.

### 👤 5. Patient accounts and login
- Each patient has their own account.
- Passwords are stored as **SHA-256 hashes**, never as plain text.

### 💾 6. Session saving and history
- Every session's results are saved to a local **SQLite / JSON** database.
- The active session is kept in `active_session.json`, so progress isn't lost.

### 🩺 7. Doctor Portal
- A **separate application** for doctors and therapists.
- Shows patients' saved sessions so the doctor can follow recovery progress over time.

### 🎨 8. Medical-grade interface
- Dark navy, clean "medical-grade" design, made to be easy to read for patients and clinicians.

---

## Why CerebroMotion?
Stroke patients need many repetitions of hand exercises, but therapist time and clinic visits are limited. Commercial systems such as Flint Rehab, Reflexion Health VERA, Kaia Health and Sword Health often need special hardware or subscriptions. CerebroMotion runs on an ordinary laptop with a webcam, so patients can practice at home while doctors still see the data.

---

## Tech Stack
- **Python**
- **MediaPipe**: hand-landmark detection
- **OpenCV**: camera capture and image enhancement
- **Tkinter**: desktop user interface
- **SQLite / JSON**: patient and session data
- Packaged as a Windows installer (`NSCMedicalSuite_Setup.exe`)

## System Requirements
- Windows PC
- Webcam (built-in or USB)

---

## References
- American College of Sports Medicine (ACSM). (2009). *Progression models in resistance training for healthy adults.* Medicine & Science in Sports & Exercise.
- Haff, G. G., & Triplett, N. T. (Eds.). (2015). *Essentials of Strength Training and Conditioning* (4th ed.). Human Kinetics.

## Author
**Pannawat Khoonton** and team, Sirindhorn International Institute of Technology (SIIT), Thammasat University
