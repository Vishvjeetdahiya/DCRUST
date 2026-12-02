<div align="center">

```text
       /\_/\       /\_/\
      ( o.o )     ( -.- )
       > ^ <       > ^ <
     attending     bunking
```

# DCRUST Attendance Tracker

Fast attendance, bunk projections, and session records without the Samarth lag.

[![Live Site](https://img.shields.io/badge/Live%20Site-vishvjeetdahiya.github.io%2FDCRUST-7928CA?style=for-the-badge&logo=githubpages&logoColor=white)](https://vishvjeetdahiya.github.io/DCRUST/)
[![WhatsApp Group](https://img.shields.io/badge/WhatsApp-Community-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://chat.whatsapp.com/DjYe0ubx4tvLR9yyRR54hJ)
[![Free Forever](https://img.shields.io/badge/Free-Forever-blue?style=for-the-badge)](https://github.com/Vishvjeetdahiya/DCRUST)
[![Author](https://img.shields.io/badge/By-Vishvjeet%20Dahiya-FF69B4?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/vishvjeetdahiyaa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-vishvjeet--dahiya-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/vishvjeet-dahiya-2189bb432)
[![Discord](https://img.shields.io/badge/Discord-%40pookie__hoon-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/1503823400479756360)

<br/>

**[Open Attendance Tracker](https://vishvjeetdahiya.github.io/DCRUST/)** &nbsp;&bull;&nbsp; **[WhatsApp Community](https://chat.whatsapp.com/DjYe0ubx4tvLR9yyRR54hJ)** &nbsp;&bull;&nbsp; **[Report Issue](https://github.com/Vishvjeetdahiya/DCRUST/issues)** &nbsp;&bull;&nbsp; **[Creator Profile](https://www.instagram.com/vishvjeetdahiyaa)**

</div>

---

## Overview

Samarth takes too many clicks, logs out repeatedly, and forces you to calculate attendance manually.

This tracker gives you what you need immediately:

- Overall and subject-wise attendance percentages at a glance
- Exact safe bunks left across the semester before dropping below 75%
- Required classes to attend if your attendance is below 75%
- Full session history with class dates, time slots, and status filters

---

## Preview

<p align="center">
  <img src="docs/images/desktop-dark.png" alt="DCRUST Attendance Tracker main dashboard in dark theme showing subject-wise attendance, safe bunks, and overall summary" width="800">
  <br/>
  <sub><b>Main Dashboard (Dark Theme)</b> &mdash; Subject-wise attendance, 75% bunk projections, semester selector, and overall summary.</sub>
</p>

<p align="center">
  <img src="docs/images/session-history.png" alt="Expanded course view showing safe bunk projection details and session history cards with Present, Absent, and Leave filters" width="800">
  <br/>
  <sub><b>Subject Session History</b> &mdash; Click any course to see projection details, teacher info, and filterable class-by-class records.</sub>
</p>

<p align="center">
  <img src="docs/images/desktop-light.png" alt="DCRUST Attendance Tracker main dashboard in light theme" width="800">
  <br/>
  <sub><b>Light Theme</b> &mdash; Clean daylight mode with instant toggle from the top-right corner.</sub>
</p>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/mobile-dark.png" alt="Mobile view showing compact subject attendance cards" width="290">
      <br/>
      <sub><b>Mobile View</b> &mdash; Clean card layout built for phones.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/mobile-history.png" alt="Mobile expanded subject session history with 2-column date cards" width="290">
      <br/>
      <sub><b>Mobile Session History</b> &mdash; Tap any subject to inspect past classes.</sub>
    </td>
  </tr>
</table>

---

## Features

```text
      |\      _,,,---,,_
ZZZzz /,`.-'`'    -.  ;-;;,_
     |,4-  ) )-,_. ,\ (  `'-'
    '---''(_/--'  `-'\_)
```

| Feature                          | Description                                                                                                                                                                                                        |
| :------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bunk & Attendance Calculator** | Shows exact safe bunks left across the semester when at or above 75%, or classes needed to reach 75% (and alerts if recovery is no longer possible). Approved leaves are excluded from your attendance percentage. |
| **Instant Live Fetch**           | Fetches all your enrolled subjects in parallel so you get your complete attendance in seconds (speed depends on Samarth portal response time).                                                                     |
| **Credential Autofill**          | Saves your roll number and password locally on your device for 1-tap checking.                                                                                                                                     |
| **Session History**              | Click any subject to view recorded classes with date, time slot, teacher name, and `Present` / `Absent` / `Leave` filter buttons.                                                                                  |
| **Semester Switcher**            | Automatically selects your latest active semester and lets you switch between semesters or view all semesters together.                                                                                            |
| **Anti-Abuse Protections**       | Automatic cooldown after repeated wrong password attempts, rate-limiting, and origin protection.                                                                                                                   |
| **Dark & Light Themes**          | Switch cleanly between dark and light themes with instant persistence.                                                                                                                                             |
| **Forgot Password**              | Direct button to the official Samarth password reset page.                                                                                                                                                         |

---

## Getting Started

No installation or account setup required — just open the website in any phone or desktop browser:

1. Open the **[DCRUST Attendance Tracker](https://vishvjeetdahiya.github.io/DCRUST/)**.
2. Enter your **Samarth roll number** and **password**, then tap **Check attendance**.
3. Wait a few seconds while your attendance is fetched from Samarth.
4. Check your **subject-wise percentages**, **safe bunks**, or **classes needed to attend**, plus your semester summary at the bottom.
5. Tap any subject row to view past class dates, time slots, and filter by **Present**, **Absent**, or **Leave**.

---

## Privacy & Open Source

```text
   /\_/\
  ( ='.' )
  (")_(")
```

- **100% Open Source**: Fully transparent, public code on GitHub. Anyone can inspect, verify, or self-host it.
- **No Data Stored on Any Server**: Your passwords, roll numbers, and attendance records are never saved to any database or disk. Credentials are used only in memory during the fetch to retrieve your records from Samarth (recent attendance responses are briefly held in temporary server memory for up to 10 minutes to speed up repeat refreshes and then expire automatically).
- **Saved Only on Your Device**: Your roll number, password (for 1-tap autofill), and dark/light theme preference stay strictly inside your own browser's local storage.
- **Always Free**: No ads, no tracking cookies, and no paywalls. Free for everyone, forever.
- **One-Tap Wipe**: Clicking **clear** at the bottom of the attendance view immediately removes your saved credentials and clears your records from the screen.

---

## FAQ

**Is DCRUST Attendance Tracker free?**  
Yes, it is completely free with no ads or paid tiers.

**Do I need to install anything?**  
No. It works directly in your browser on both mobile and desktop.

**Do I need my Samarth login credentials?**  
Yes, enter the same roll number and password you use on `dcrustm.samarth.edu.in`.

**Are my credentials stored anywhere?**  
No server or database ever stores your login details. They are only stored locally in your own browser for autofill, and you can delete them anytime by clicking **clear**.

**How are leaves counted?**  
Approved leaves are kept separate and do not count as absences. Your attendance percentage is calculated only from your Present and Absent classes.

**Can I see how many classes I can safely bunk?**  
Yes. Subjects at 75% or above show how many classes you can safely bunk across the semester. Subjects below 75% show how many classes you must attend to reach 75% (or let you know if 75% can no longer be reached with the remaining classes).

**Does this replace the official Samarth portal?**  
No. This is an unofficial tool for DCRUST students that fetches your official Samarth attendance and displays it in a simpler, faster layout.

**What should I do if fetching fails or takes too long?**  
Double-check your roll number and password (3 failed login attempts trigger a temporary 3-minute cooldown). If Samarth itself is running slow or under maintenance, wait a few moments and try again, or tap **Forgot password** if you need to reset your Samarth password.

---

<div align="center">

Maintained by Vishvjeet Dahiya

</div>
