# Exam Advantage

Exam Advantage is a free study program for ISC2, ISACA, CompTIA, EC-Council and PECB certifications, by [Certification Tool and Die, Ltd. Co.](https://www.certificationtoolanddie.com). Each course follows its exam outline objective by objective: a study page for every topic with a Deep Dive, a Real-World Example and an Exam Tip, practice questions with an explanation for every answer, progress tracking, review scheduling, read-aloud and a continuing-education report (CPE, CEU, ECE or CPD, depending on the certifying body). Exam Advantage works alongside [Examulator](https://github.com/ctdltd/Examulator), the practice-exam program: each can open the matching topic or objective in the other.

This repository holds the program downloads. Courses are published separately, in [ctdltd/ExamAdvantage-Courses](https://www.github.com/ctdltd/ExamAdvantage-Courses): the app lists them and downloads the ones you want to study. 

You can read more about Exam Advantage on our website: [www.certificationtoolanddie.com/exam-advantage](https://www.certificationtoolanddie.com/exam-advantage)

## Versions

Programs are versioned as YYDDD.HHmm: the year and day of the year, then the time of the release (26312.0216 = 8 November 2026, 02:16). 

## Downloads

Get the files from the [latest release](https://github.com/ctdltd/ExamAdvantage/releases/latest).

| File | For |
|---|---|
| ExamAdvantage2-Program-win_x64-{version}.zip | Windows 10/11 (x64; also runs on Windows on Arm) |
| ExamAdvantage2-Program-osx_arm64-{version}.zip | macOS on Apple Silicon |
| ExamAdvantage2-Program-osx_x64-{version}.zip | macOS on Intel |
| ExamAdvantage2-Program-linux_x64-{version}.zip | Linux (x64) |
| EXAMADVANTAGE-{version}.apk | Android, for side-loading (the same app is on Google Play) |
| SHA256SUMS.txt | Checksums for every file in the release |

The PC programs are self-contained: they need no .NET, Node.js or other runtime installed. No account is required, there are no ads, and no telemetry.

ExamAdvantage-Program-{version}.zip, the browser version that ran on Node.js, is retired: 26312.0216 is its last release. It is available here so older users can update to the newer version to get bug fixes, but we will not be publishing further updates for it. See Moving from the browser version if you are currently on the browser version. If you are a new user, please use one of the ExamAdvantage2 zip files for installation.

## Installing

- Windows: unzip the program zip into a folder of your choice (for example C:\ExamAdvantage) and run ExamAdvantage.Web.exe. If Windows SmartScreen warns about an unrecognized app, choose More info, then Run anyway. If you're concerned about viruses, etc. then by all means please scan the installation files yourself, and do not simply run them because we're saying "trust us". (You are, after all, studying for a Cybersecurity examination! :) )
- macOS: unzip into a folder of your choice. In Terminal, in that folder, run chmod +x ExamAdvantage.Web and xattr -dr com.apple.quarantine . once, then start it with ./ExamAdvantage.Web. If macOS still refuses to run it (for example "killed" on Apple Silicon), run codesign --force --sign - ExamAdvantage.Web in the same folder and try again.
- Linux: unzip into a folder of your choice, run chmod +x ExamAdvantage.Web once, then ./ExamAdvantage.Web.
- Android: install from Google Play, or allow installs from unknown sources and open the APK.

The PC program opens in your web browser at http://localhost:5000. Keep its window (the console) open while you study; closing it stops the program. If another program already uses port 5000, start it with another port, for example ExamAdvantage.Web --urls http://localhost:5050.

Then choose a certifying body's tab and click a course to download it. Downloads are checked against their published SHA-256 before they are installed.

## Where your data is kept

On the PC, courses and your progress (progress.db) are kept in your user profile, not in the program folder, so a new version in any folder finds them:

- Windows: %LOCALAPPDATA%\CertificationToolAndDie\ExamAdvantage
- macOS and Linux: ~/.local/share/CertificationToolAndDie/ExamAdvantage

Versions up to 26312.0216 kept them in the db folder inside the program folder. The first time 26312.1258 or later starts, it copies that folder to the new place (with many courses this takes a minute; the program window shows each file), checks every copy and leaves the old folder as it was. You can delete the old db folder once everything works.

To keep everything beside the program instead (for example on a USB stick), create a file named appsettings.Local.json in the program folder containing `{ "ExamAdvantage": { "DataPath": "db" } }`. Updates never change that file.

On Android they are kept inside the app.

To make a copy of your progress, notes, bookmarks and preferences, use Manage progress at the bottom of the screen and choose Download backup. A backup restores on any device and in any version of ExamAdvantage, including the browser version and Android.

## Updating

- Courses: the course list shows when a newer version of an installed course is published; click it to update. Your progress is kept.
- PC programs: When you run the program, it checks for a new version in the GitHub repo and, if one exists, shows a banner at the top of the screen. Click Update now: the program closes, downloads the new version, checks its SHA-256, installs it and starts again in a new browser tab. Nothing is installed until you click, and your courses and progress are never touched. Make a backup first if you want to be safe. Versions up to 26312.0216 have no banner: install 26312.1258 or later by hand once (unzip it over your program folder or into a new one).
- Android: Google Play updates the app, and the app offers each new version itself ("Restart to update"); with the APK, install the new APK over the old one.

## Installing a course by hand

Optional, PC only: useful on a machine that can't reach GitHub from inside the program.

Download ExamAdvantage-Course-{course id}-{version}.zip from the course releases (for example ExamAdvantage-Course-ISC2_CISSP_2027-26308.01.zip). Every course published so far stays available; the course list in the program always offers the newest. Check it against that release's SHA256SUMS.txt (see below). With the program closed, copy db/{course id}.db from the zip into your data folder (see Where your data is kept), then start the program.

## Moving from the browser version

The browser version (`ExamAdvantage-Program-*.zip`, started with launch.bat or launch.sh and run on Node.js) is no longer updated; 26312.0216 is its last release. It keeps working and still downloads course updates, but new program features and fixes come only in ExamAdvantage2. To move:

1. In the browser version, choose Manage progress at the bottom of the screen and Download backup.
2. Install ExamAdvantage2 (above) and download your courses in it.
3. In ExamAdvantage2, choose Manage progress, pick the backup file and restore it.

## Checking a download:

Compare the file's SHA-256 with SHA256SUMS.txt (GitHub also shows each file's SHA-256 on the release page):

- Windows (PowerShell): Get-FileHash .\ExamAdvantage2-Program-win_x64-....zip -Algorithm SHA256
- macOS / Linux: shasum -a 256 ExamAdvantage2-Program-....zip

## Support

Reddit message to u/mikedn02908, the r/ctdltd subreddit, or support@certificationtoolanddie.com. For a problem with the program, say which version and which platform you use, and what you did just before it happened.

## Changelog

Newest first. Note: This changelog shows a history for the program front-end only. To see the changelog for the courses, visit the ExamAdvantage-Courses repository.

<!-- changelog -->

### 26361.1611 - 2026-12-27

**Programs:** ExamAdvantage2 (Windows, macOS, Linux) · ExamAdvantage (Android APK)

Ready for three new certifying bodies: OffSec, GIAC and Hack The Box. Full notes: [ExamAdvantage on GitHub](https://github.com/ctdltd/ExamAdvantage).

**New**
- **OffSec, GIAC and Hack The Box tabs** for courses that arrive in a coming course update.
- **Course tabs** wrap to a second row when they don't fit, and an empty tab says when its courses are on the way.
- **Examulator links** open the right objective in OffSec, GIAC and Hack The Box courses.

**Fixes**
- **Translation notice** no longer needs a new name each time a certifying body is added.

**Upgrade:** desktop: click **Update now** when the banner appears, or install this version by hand. Android: from the Play Store. iPhone and iPad: from the App Store. Progress, notes, bookmarks and backups carry over.

### 26360.2220 - 2026-12-26

**Programs:** ExamAdvantage2 (Windows, macOS, Linux) · ExamAdvantage (Android APK)

Know where you stand: a calibration score, mastery by exam objective, an exam-readiness meter and a daily goal. Full notes: [ExamAdvantage on GitHub](https://github.com/ctdltd/ExamAdvantage).

**New**
- **Exam readiness:** your estimated score if the exam were today, against the pass line, with the domain where study helps most.
- **Mastery by objective:** each official exam objective moves from Studied to Practiced, Proven and Mastered as you answer its pages well.
- **Calibration score:** how well your self ratings match your results, from Bullseye to Off target.
- **Daily goal and weekly streak:** a small daily target set from your exam date. Five active days make a week, so days off cost nothing.
- **Pace to your exam:** whether you're on pace, tight or behind, and how many new objectives a week close the gap.

**Fixes**
- **Privacy Policy** link on the start screen opens the Exam Advantage policy (it opened Examulator's).

**Upgrade:** desktop: click **Update now** when the banner appears, or install this version by hand. Android: from the Play Store. iPhone and iPad: from the App Store. Progress, notes, bookmarks and backups carry over, and the new scores appear from the progress you already have.

### 26348.0755 - 2026-12-14

**Programs:** ExamAdvantage2 (Windows, macOS, Linux) · ExamAdvantage (Android APK)

A signed Mac app, a Quit button, and room for two new certifying bodies: CSA and IAPP. Full notes: [ExamAdvantage on GitHub](https://github.com/ctdltd/ExamAdvantage).

**New**
- **Mac:** ExamAdvantage is now a signed, notarized Mac app (DMG for Apple silicon and Intel) that opens with a double-click.
- **Quit button** in the top bar of the desktop program.
- **CSA and IAPP tabs** for the CCSK, CCSK Plus, AIGP, CIPM, CIPP/A, CIPP/C, CIPP/E, CIPP/US and CIPT courses, which arrive in a course update.

**Fixes**
- **Mac:** the program no longer fails to start when AirPlay Receiver holds its port.

**Upgrade:** desktop: click **Update now** when the banner appears, or install this version by hand (Mac: install the new app once from the DMG). Android: from the Play Store. Progress, notes, bookmarks and backups carry over.

### 26341.1952 - 2026-12-07

**Programs:** ExamAdvantage2 (Windows, macOS, Linux) · ExamAdvantage (Android APK)

Faster on large courses on Android, and color themes of your own. Full notes: [ExamAdvantage on GitHub](https://github.com/ctdltd/ExamAdvantage).

**New**
- **Your own color themes:** Classic Blue, and Make my own theme in Accessibility Options: ten colors and a font, with a live preview and contrast checks. Share a theme as a code or import one.
- **CompTIA SecAI+ and SecOT+** are now in the built-in course list.

**Fixes**
- **Android:** large courses such as ISC2 AI Security no longer show "app isn't responding" when you open pages or continue where you left off. Course data now loads and saves in the background.

**Upgrade:** desktop: click **Update now** when the banner appears, or install this version by hand. Android: from the Play Store. Progress, notes, bookmarks and backups carry over.

### 26341.1457 - 2026-12-07

**Programs:** ExamAdvantage (browser version, final release)

- Final release of the browser version of ExamAdvantage, which is now retired. At start it shows a notice pointing to the new ExamAdvantage for Windows, macOS, Linux, Android and (when published) iPhone and iPad: https://www.CertificationToolAndDie.com/exam-advantage
- To move your progress, make a backup in the browser version and restore it in the new version.

### 26330.0657 - 2026-11-26

**Programs:** ExamAdvantage2 (Windows, macOS, Linux) · ExamAdvantage (Android APK)

Shorter ways through a course, and a study plan built from your weak points. Full notes: [ExamAdvantage changelog](https://www.certificationtoolanddie.com/exam-advantage/changelog).

**New**
- **Reading modes:** Full, Core (main text and Exam Tip; deep dive and example folded) or Key points (the Exam Tip only), chosen on every page.
- **Key points review:** the Exam Tips of a section, or the whole course, on one page.
- **Study plan:** the pages to read next, weighted by the exam's domains and your results, in the mode each needs, spread over the days to your exam; Examulator can send it your practice results.
- **CISM 2026** in the course list under ISACA, next to CISM 2024.

**Upgrade:** desktop: click **Update now** when the banner appears, or install this version by hand. Android: from the Play Store. Progress, notes, bookmarks and backups carry over.

### 26325.1647 - 2026-11-21

**Programs:** ExamAdvantage (browser version, final release)

- Final release of the browser version of ExamAdvantage, which is now retired. At start it shows a notice pointing to the new ExamAdvantage for Windows, macOS, Linux, Android and (when published) iPhone and iPad: https://www.CertificationToolAndDie.com/exam-advantage
- To move your progress, make a backup in the browser version and restore it in the new version.

### 26325.1552 - 2026-11-21

**Programs:** ExamAdvantage2 (Windows, macOS, Linux) · ExamAdvantage (Android APK)

Two new CMMC courses, and new courses now reach the app without a program update. Full notes: [ExamAdvantage changelog](https://www.certificationtoolanddie.com/exam-advantage/changelog).

**New**
- **CMMC Certified Assessor (CCA)** and **CMMC Certified Professional (CCP)** in the course list under ISACA: 17,117 pages and 39,645 practice questions between them, current to 32 CFR Part 170, the DFARS phase-in and NIST SP 800-171 Rev 2. Download them like any other course (course release 26324.01).
- **The course list updates itself:** when a new course is published, it appears in the course list at the next start, without a program update. If a course needs a newer program, the list says how many more courses an update would bring.

**Changed**
- Security updates to the .NET packages the program uses.

**Upgrade:** desktop: click **Update now** when the banner appears, or install this version by hand. Android: from the Play Store. Progress, notes, bookmarks and backups carry over.

### 26312.1258 - 2026-11-08

**Programs:** ExamAdvantage2 (Windows, macOS, Linux) · ExamAdvantage (Android APK)

Updates now offer themselves, as in Examulator. Full notes: [ExamAdvantage changelog](https://www.certificationtoolanddie.com/exam-advantage/changelog).

**New**
- **Desktop update banner:** when a newer version is published, the program says so; **Update now** downloads it, checks its SHA-256, installs it and restarts the program. Nothing is installed until you click, and never during a quiz or a course download.
- **Android in-app updates** for copies installed from Google Play: the new version downloads in the background, then "Restart to update".
- **Desktop data in your user profile:** `%LOCALAPPDATA%\CertificationToolAndDie\ExamAdvantage` (macOS and Linux: `~/.local/share/CertificationToolAndDie/ExamAdvantage`). The first start copies the old `db` folder there, checks it and leaves the original. For a portable copy, put `{ "ExamAdvantage": { "DataPath": "db" } }` in `appsettings.Local.json` beside the program.

**Changed**
- Courses and program updates come only from GitHub; Google Drive and the versions page are no longer read.
- The browser version (Node.js) is retired: 26312.0216 is its last release. Move with **Manage progress**: download a backup there and restore it in the desktop program.

**Fixes**
- An Examulator "Study this topic" link now installs a course that is published only on GitHub.

**Upgrade:** desktop: install this version by hand once (unzip over the old folder or into a new one); after that, updates offer themselves. Android: from the Play Store. Progress, notes, bookmarks and backups carry over.

### 26312.0216 - 2026-11-08

**Programs:** ExamAdvantage2 (Windows, macOS, Linux) · ExamAdvantage (Android APK)

The first program update since 26272_01. Full notes: [ExamAdvantage changelog](https://www.certificationtoolanddie.com/exam-advantage/changelog).

**New**
- **Five certifying bodies:** CompTIA, EC-Council and PECB join ISC2 and ISACA, each with its own tab in the course list. CompTIA CySA+ 2026 is the first new course; 22 more are listed and appear as they are published. ISC2's AI Security Certification (AISC) is listed too.
- **Deep dive subtitles:** every Deep Dive shows its own heading, and it is read aloud with the section.
- **Your language:** menus, buttons, messages and reports in Simplified Chinese, Spanish, Japanese, German, French, Korean and Portuguese (Brazil). Course text can be translated on the device on iPhone and iPad (iOS 26 and later) and on the desktop in Chrome and Edge.
- **More than one edition of a course,** side by side (for example CISSP 2024 and CISSP 2027).
- **Links with Examulator** in both directions: "Practice this objective in Examulator" and "Study this topic".
- **Continuing-education report named per body:** CPE, CEU, ECE or CPD.

**Safer and more reliable**
- Progress is never overwritten by a damaged or older copy; backups and restores are complete and take effect at once; two windows on one course merge their progress.
- Updates come from GitHub first, then Google Drive, and every download is checked against its SHA-256.
- The browser version saves progress to its server again, accepts requests only from this computer, and installs updates in stages with rollback.

**Fixes**
- The app's own fonts load as designed; charts and reading speed work with a comma decimal mark; search finds terms like 802.1X and C++.
- Android: Google ML Kit removed (smaller app; translation on Android is off for now), the launcher icon, backup export and import.

**Upgrade:** Android from the Play Store; desktop: install the new build; browser version: it updates itself. Saved progress, notes, bookmarks and backups carry over.
