# 🚓 Digital FIR Assistant

### A console-based First Information Report (FIR) filing system that helps police station staff classify a crime, capture complainant details and cite the applicable legal section, all in one guided flow.

![Language](https://img.shields.io/badge/language-C-blue)
![Type](https://img.shields.io/badge/type-Course%20Project-lightgrey)
![Domain](https://img.shields.io/badge/domain-Public%20Safety%20%26%20Legal%20Tech-red)

---

## 📌 The Problem

Filing an FIR is the first step to justice in India, but the process is often the biggest barrier:

- **Complainants don't know which law applies.** Is a fake bank call "cheating", "identity theft" or "phishing"? Under which section is it registered?
- **Manual, handwritten FIRs are slow and inconsistent.** Missing fields, illegible handwriting and varying formats cause delays down the line.
- **Vulnerable victims need support at the moment of filing.** Survivors of domestic violence or crimes against women often need helpline information immediately, not later.
- **Cybercrime is rising faster than awareness.** Phishing, identity theft, ransomware and cyberstalking are now everyday crimes, yet most people can't name them, let alone report them correctly.

## 💡 The Solution

**Digital FIR Assistant** guides the officer at the desk through a structured, menu-driven workflow:

1. **Authenticate** the officer.
2. **Choose a crime category**, from assault to cyber fraud.
3. **Pick the specific offence**, with a plain-language definition shown beside every option so the right choice is obvious.
4. **Capture complainant details** through a standard form, so every FIR has the same fields.
5. **Instantly display the legal section and punishment** that applies to that offence.
6. **Save a permanent record** to a log file.

For crimes against women and domestic violence, the system also **surfaces a support helpline number at the moment of filing**.

> **Goal:** reduce the time, confusion and inconsistency involved in registering an FIR, and make legal information accessible at the point where it matters most.

---

## ✨ Key Features

| Feature | What it does |
|---|---|
| 🔐 **Login gate** | Only authorised users can file cases; password input is masked with `*` as it is typed |
| 🗂️ **6 crime categories, 39 offence types** | Assaults, Cyber Frauds, Domestic Violence, Crimes Against Women, Accident Cases, Theft |
| 📖 **Plain-language definitions** | Each offence is explained in simple terms before selection, helping reduce mis-classification |
| ⚖️ **Legal section lookup** | Displays the relevant IPC / IT Act 2000 section and prescribed punishment immediately |
| 🧾 **Standardised complainant form** | Date of incident, name, age, DOB, phone, Aadhaar number, address |
| 💾 **Persistent record keeping** | Every FIR is appended to `details.txt` with the offence, section and punishment |
| 🆘 **Helpline integration** | Support helpline is shown for domestic-violence cases |
| 🎨 **Colour-coded terminal UI** | ANSI colours and typed-out headings for a clear, readable console experience |
| ✅ **Input guarding** | Invalid menu choices are rejected and re-prompted; failed logins are retried |

---

## 🧭 How It Works

```mermaid
flowchart TD
    A[Start: Police station welcome screen] --> B[Officer enters username & masked password]
    B --> C{Credentials valid?}
    C -- No --> B
    C -- Yes --> D[Select crime category 1-6]
    D --> E[View offences with plain-language definitions]
    E --> F[Select specific offence]
    F --> G[Enter complainant details]
    G --> H[Display legal section + punishment]
    H --> I[Append full record to details.txt]
    I --> J[Confirmation message to complainant]
```

## 🗃️ Offence Coverage

| # | Category | Offences covered |
|---|---|---|
| 1 | **Assaults** (8) | Simple, Aggravated, Sexual, Domestic, With intent to rob, On a police officer, With a deadly weapon, With intent to cause grievous hurt |
| 2 | **Cyber Frauds** (6) | Phishing, Identity theft, Malware, Social engineering, Cyberstalking, Ransomware |
| 3 | **Domestic Violence** (6) | Physical, Sexual, Emotional, Psychological, Financial abuse, Stalking |
| 4 | **Crimes Against Women** (7) | Rape, Sexual harassment, Dowry death, Domestic violence, Acid attack, Human trafficking, Stalking |
| 5 | **Accident Cases** (5) | General exception, Rash driving, Causing hurt, Grievous hurt, Death by negligence |
| 6 | **Theft** (7) | Simple theft, Theft by deception, Robbery, Burglary, Motor vehicle theft, Cyber theft (criminal breach of trust, cheating) |

## 🖥️ Sample Session (illustrative data)

```text
                 welcome to police station
        ------------------------------------------------------
                 First Information Report

 Enter your login details:
Enter username: officer1
Enter password: ********

 select your option to file a case:
        1.categories of Assaults
        2.categories of cyber frauds
        3.Categories of Domestic violence
        4.categories of Crimes against women
        5.categories of Accident cases
        6.categories of theft

 Enter your choice from the above list: 2

 FIR categories of cyber frauds
 1.PHISHING
        ---about bank issues, socialization in email or on website.
 ...
 enter choice for cyber frauds: 1

Fill the Data
 Date of incident: 12/11/2026
Enter name: ...

- phishing frauds -
 Under Section 66
 The punishment for this offense is imprisonment for up to 3 years, a fine of 5,00,000rs, or both.

 Case has been filed successfully with your details!
```

---

## 🛠️ Tech & Concepts Demonstrated

- **Language:** C (C99-style, console application)
- **Core programming concepts:** structures (`struct Person`), functions, nested `switch` / `while` control flow, pass-by-pointer and pass-by-value, string handling, loops
- **File handling:** appending records with `fopen` in `a+` mode, `fprintf`, error checking on file open
- **Terminal UX:** ANSI escape codes for colour and text style, character-by-character "typing" effect, masked password input via `_getch()`
- **Domain modelling:** translating Indian criminal and cyber law (IPC and IT Act, 2000) into a structured, navigable decision tree

## ▶️ Build & Run

**Requirements:** a C compiler on Windows (e.g., MinGW-GCC or Dev-C++). The program uses `conio.h` for masked password entry, so it is Windows-oriented.

```bash
gcc PSP_COURSE_PROJECT_CODE.c -o fir_system
./fir_system
```

On launch, log in with an authorised account. Filed cases are appended to `details.txt` in the same folder.

> ⚠️ Credentials in the demo build are placeholders for coursework. See the security roadmap below.

## 📁 Project Structure

```text
.
├── PSP_COURSE_PROJECT_CODE.c   # Full application source
├── details.txt                 # Generated at runtime: FIR records (git-ignored)
└── README.md
```

---

## 🔒 Known Limitations & Security Roadmap

This began as a first-year-style programming course project, and I have deliberately documented where it falls short of a production system. As a cybersecurity graduate, I treat these as the most valuable part of the project:

| Area | Current state | Planned improvement |
|---|---|---|
| **Authentication** | Credentials are hard-coded in the source | Move to a credential store with **salted password hashing** (bcrypt / Argon2); no secrets in code |
| **Sensitive data (Aadhaar, phone)** | Stored in plain text in `details.txt` | **Encrypt at rest**, mask Aadhaar (show last 4 digits only), and align with the **Digital Personal Data Protection Act, 2023** |
| **Input handling** | `scanf("%s")` stops at spaces (e.g., multi-word names and addresses) and is not length-bounded | Use bounded input (`fgets` / width-limited `scanf`) to prevent truncation and **buffer overflows** |
| **Data layer** | Flat text file, no search, no unique ID | Migrate to **SQLite** with an auto-generated FIR number, timestamps and retrieval/search |
| **Legal accuracy** | Sections are mapped from IPC / IT Act references | Review all mappings and update them for the **Bharatiya Nyaya Sanhita (BNS)**, which replaced the IPC for offences from July 2024 |
| **Code structure** | Repeated blocks per offence | Refactor to a **data-driven table** (offence → section → punishment) to remove ~40 duplicated blocks and make updates trivial |
| **Audit trail** | None | Log who filed which FIR, and when |
| **Accessibility** | English, terminal only | Telugu / Hindi support, then a web or mobile front end |

## 🎓 What I Learned

- **Thinking about a real-world process first, code second:** mapping how an FIR actually flows before designing the menus.
- **Designing for a human under stress:** plain-language definitions and a guided path matter more than feature count.
- **Security from the other side of the desk:** building a system that handles identity data taught me exactly why hard-coded credentials, plaintext storage and unchecked input are real risks, which is the mindset I now bring to **vulnerability assessment and management** work.
- **Technical debt is visible:** duplicated logic across dozens of `case` blocks is exactly what a table-driven design should replace.

## 👥 Team

Built as a group course project (Programming for Problem Solving).

- Sathwik
- Abhinayasri
- Madhavan
- Souhruday

## ⚠️ Disclaimer

This is an **educational prototype**. It is not connected to any police system and does not constitute legal advice. Legal sections and punishments shown must be verified against current law before any real-world use.

---

*If you're a recruiter or engineer reviewing this, I'd welcome feedback, especially on the security roadmap above.*
