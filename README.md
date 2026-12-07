# DDBMS Concurrency Control Simulator | شبیه‌ساز همروندی در پایگاه‌داده توزیع‌شده

> Graphical Python & Tkinter simulator demonstrating **Concurrency Control Mechanisms** in **Distributed Database Management Systems (DDBMS)** — including Two-Phase Locking (2PL), Timestamp Ordering, and Distributed Deadlock Detection.

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)]()
[![Tkinter](https://img.shields.io/badge/GUI-Tkinter-blue?style=for-the-badge)]()
[![Portfolio](https://img.shields.io/badge/Portfolio-Details-purple?style=for-the-badge)](https://hamidrezamehrabadi.ir/projects/concurrency.html)

---

## English Overview

An interactive desktop simulator for database systems students and engineers to visualize how **distributed transactions** coordinate across multiple nodes without violating serializability.

### Key Features
- **Two-Phase Locking (2PL):** Visualize shared/exclusive lock acquisition, lock release, and conflict blocking.
- **Timestamp Ordering:** Simulate transaction ordering based on timestamps to prevent dirty reads and lost updates.
- **Deadlock Handling:** Detect wait-for cycles and demonstrate resolution strategies across distributed sites.
- **Step-by-Step Timeline:** Clear Tkinter GUI showing transaction states (`Active`, `Waiting`, `Committed`, `Aborted`).

### Quick Start
```bash
git clone https://github.com/hmplus28/DDBMS-Concurrency-Simulator.git
cd DDBMS-Concurrency-Simulator
python main.py
```

---

## معرفی فارسی — شبیه‌ساز همروندی در پایگاه‌های داده توزیع‌شده

یک ابزار گرافیکی آموزشی با **Python** و **Tkinter** برای شبیه‌سازی و نمایش بصری الگوریتم‌های **کنترل همروندی در پایگاه‌های داده توزیع‌شده (DDBMS)**.

### ویژگی‌های کلیدی
- **قفل‌گذاری دوفازی (2PL):** نمایش دریافت و آزادسازی قفل‌های اشتراکی و انحصاری بین گره‌ها.
- **ترتیب‌بندی برچسب زمان (Timestamp Ordering):** جلوگیری از تداخل تراکنش‌ها و به‌روزرسانی‌های ازدست‌رفته.
- **مدیریت بن‌بست (Deadlock):** شناسایی چرخه‌های انتظار و نمایش وضعیت هر تراکنش در رابط گرافیکی.

---

**Author / توسعه‌دهنده:** [Hamidreza Mehrabadi](https://hamidrezamehrabadi.ir/projects/concurrency.html)
