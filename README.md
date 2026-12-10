# RLIMS Attendance & Lesson Plan System PRO

A single HTML file (`rlims-attendance-pro.html`). No install needed — open it in any browser (Chrome recommended). All data is stored in that browser only (localStorage), so each computer/faculty member keeps their own data unless you export and share files.

## Tabs

### ✅ Mark Attendance
1. Choose Academic Year, Subject/Activity, Section, Hour, Faculty and Date.
2. If a lesson plan has been imported for that subject, a **topic picker** appears — it auto-selects the next uncovered topic and fills Unit, Chapter, Hours Allotted and Topic Covered. Use **⏭ Next pending topic** to jump ahead, or pick manually.
3. Click **Load Student Roster**.
4. Mark each student Present / Absent / OD. Use the search box, **Mark All**, or **Invert P/A** to speed this up.
5. Use the buttons at the bottom:
   - **💾 Save to Dashboard** — stores this session so it shows up in reports (saving again for the same date/hour/subject/section updates it).
   - **📥 Download Excel** — a coloured, centered, upper-case Excel file of this session.
   - **☁️ Upload to Google Drive** — sends the same Excel file to the configured Drive endpoint.
   - **📋 Copy Absentee Message** — copies a WhatsApp-ready list of absentees and OD students.

### 📊 Dashboard & Reports
- Filter by year, subject and date range.
- See total sessions, hours taken, average attendance and lesson-plan progress bars.
- See a daily attendance % chart, student-wise attendance (colour-coded: green ≥85%, amber 75–84%, red <75%), and a list of saved sessions (each deletable).
- **📥 Report** downloads a two-sheet Excel (student summary + full session log), same styling.
- **🗑** clears all saved records from this browser (cannot be undone).

### 🎓 Students
Upload an Excel/CSV with columns `Roll_No, Student_Name, Year, Section_Specialization` to replace the student list, or restore the built-in default list.

### 👩‍🏫 Staff Import
Upload an Excel/CSV with columns `Staff_ID, Staff_Name, Subject, Year` to auto-fill the Faculty field for matching subjects.

### 📚 Lesson Plans
- **⬇ Download Sample Template** gives a ready-made Excel file in the required format.
- **Upload** one or more Excel/CSV lesson plan files (one per subject). Expected format:
  - Row 1: `CODE | SUBJECT NAME | LESSON PLAN`
  - Row 2: `Visiting Faculty : Name`
  - A header row with **Unit No, Chapter No, Topic, Hour** (any order, found automatically)
  - Topic rows below; the Unit number only needs to appear once per unit (merged cells or blank-below-first-row both work)
- Each uploaded file is matched to a subject automatically where possible; otherwise pick the subject from the dropdown before confirming import.
- Imported plans can be expanded to review all topics, or deleted.
- Once a plan is imported, its topics appear in the topic picker on the Attendance tab, with hours-covered tracked per section.

### ☁️ Drive Sync
Set the Google Apps Script Web App URL used for direct Excel uploads from the Attendance tab.

## Notes & Limits
- **Data lives in the browser.** Clearing browser data erases students, staff, lesson plans and saved sessions. Download the Dashboard report regularly as a backup.
- **Drive upload** doesn't wait for a confirmed response from the script (it's a "fire and forget" request), so the success message shows even if the upload silently fails — check your Drive folder after the first few uploads.
- **Excel styling** needs an internet connection the first time the page loads (it pulls the `xlsx-js-style` library from a CDN), same as the page's other dependencies.
