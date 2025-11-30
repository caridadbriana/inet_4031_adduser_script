# INET 4031 – Automated User Creation Script

This repository contains the automated user-creation script for the INET 4031 Assignment.  
The purpose of this project is to create Linux user accounts from an input file, set passwords,
and assign the users to supplemental groups.

---

##  Files in This Repository

### **create-users.py**
The main Python script that:
- Reads user information from standard input  
- Creates user accounts  
- Sets passwords  
- Assigns users to groups  
- Prints each action so the output can be included in the assignment submission  

### **create-users.input**
The input file used by the script.  
Format:

A dash (`-`) means no group should be assigned.

Example:

---

## 🚀 How to Run the Script

### **Dry Run (Step 4)**
This mode prints all actions without making any system changes.

### **Full Execution (Step 5)**
This creates accounts, sets passwords, and assigns groups.


You will be prompted to enter your sudo password.

---

## 🧪 Verifying User and Group Creation

After running the script, verify results with:


These commands confirm that:
- User accounts exist  
- Group assignments were applied  
- UIDs and GIDs were created correctly  

---

## 📝 Notes

- The script uses `/usr/sbin/adduser` because it creates home directories and sets default settings.
- Passwords are set using `chpasswd`.
- Group assignment lines skip any field that contains `-`.

---

## ✔️ This Repository Satisfies Submission 8 Requirements

- Fully commented Python script ✔️  
- Clear explanation of purpose ✔️  
- Instructions for running (dry-run + execution) ✔️  
- Input file format explained ✔️  
- Output verification instructions ✔️  






