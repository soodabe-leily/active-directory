# Week 1 – Active Directory Domain Services (AD DS) Lab

## 📌 Project Info
- **Category:** Network Administration
- **Duration:** 1 Week
- **Tools:** Windows Server 2019/2022, VMware/VirtualBox
- **Goal:** Install and configure an Active Directory domain for a test lab.

---

## 🖼 Network Diagram
![Network Diagram](week1_ad_diagram.png)

---

## 🇬🇧 English Documentation

### 🎯 Objective
Deploy an **Active Directory Domain Services (AD DS)** lab environment with:
- A domain controller (`lab.local`)
- Organizational Unit (OU)
- User accounts
- Domain-joined client machine

### 🛠 Requirements
- Windows Server 2019/2022 (Desktop Experience)
- 2 GB RAM, 20 GB Disk
- Static IP address

### 🚀 Steps
1. **Install Windows Server**
   - Download ISO from Microsoft website.
   - Install in VirtualBox/VMware.
   - Select **Desktop Experience** version.

2. **Set Server Name and Static IP**
   - Name: `DC1`
   - IP: `192.168.1.10`
   - Subnet: `255.255.255.0`
   - Gateway: `192.168.1.1`
   - Preferred DNS: `192.168.1.10`

3. **Install AD DS Role**
   - Open *Server Manager* → *Add Roles and Features* → Select **Active Directory Domain Services**.
   - After installation, click *Promote this server to a domain controller*.
   - Select: **Add a new forest** → Domain: `lab.local`.

4. **Create OU and User**
   - Open *Active Directory Users and Computers*.
   - Create OU: `IT`.
   - Create user: `test1` with a password.
   - Add to `Domain Users` group.

5. **Join Client to Domain**
   - Create a Windows 10 client VM.
   - Set DNS to `192.168.1.10`.
   - Join domain: `lab.local`.
   - Login with `test1` account.

---

## 🇮🇷 راهنمای فارسی

### 🎯 هدف
راه‌اندازی **اکتیو دایرکتوری (AD DS)** در یک محیط آزمایشگاهی با:
- دامین کنترلر (`lab.local`)
- ساخت OU
- ساخت حساب کاربری
- اتصال یک کلاینت به دامنه

### 🛠 پیش‌نیازها
- ویندوز سرور 2019 یا 2022 (نسخه Desktop Experience)
- رم 2 گیگ، فضای دیسک 20 گیگ
- آی‌پی ثابت

### 🚀 مراحل
1. **نصب ویندوز سرور**
   - دانلود فایل ISO از سایت مایکروسافت.
   - نصب در VirtualBox یا VMware.
   - انتخاب نسخه **Desktop Experience**.

2. **تغییر نام سرور و IP ثابت**
   - نام: `DC1`
   - IP: `192.168.1.10`
   - Subnet: `255.255.255.0`
   - Gateway: `192.168.1.1`
   - Preferred DNS: `192.168.1.10`

3. **نصب رول AD DS**
   - در *Server Manager* → گزینه *Add Roles and Features* → انتخاب **Active Directory Domain Services**.
   - بعد از نصب، گزینه *Promote this server to a domain controller* را بزنید.
   - انتخاب: **Add a new forest** → دامنه: `lab.local`.

4. **ساخت OU و کاربر**
   - باز کردن *Active Directory Users and Computers*.
   - ساخت OU به نام `IT`.
   - ساخت کاربر `test1` با رمز عبور مشخص.
   - اضافه کردن کاربر به گروه `Domain Users`.

5. **اتصال کلاینت به دامنه**
   - یک ماشین ویندوز 10 بسازید.
   - DNS را روی `192.168.1.10` قرار دهید.
   - Join کردن به دامنه `lab.local`.
   - ورود با کاربر `test1`.

---

## 📂 Outputs for GitHub
- `/screenshots` → Add screenshots for each step.
- `week1_ad_diagram.png` → Network diagram file.
- PDF version of this README in Persian & English.

---

## 📌 Notes
This project is part of a **12-week training plan** covering:
1. Network Administration (Active Directory, DNS, Group Policy)
2. DevOps (Docker, CI/CD, Monitoring)
3. Hardware Networking (Router, Switch, Firewall)

