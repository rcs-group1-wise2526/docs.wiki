# 🧭 Project Workflow – RCS Group 1 (WiSe 2025/26)

Welcome to our team Wiki!

This Wiki explains how we collaborate, communicate, and manage our work throughout the project lifecycle.


## 🧩 Overview

All teamwork follows a simple, repeatable process:

1. 🗣️ **Start a Discussion** – Plan ideas together  
2. 🧾 **Convert into Backlog Items** – Create clear tasks(maintainers only)
3. 🌿 **Work in a Branch** – Develop safely and transparently  
4. 🧱 **Open a Draft PR** – Share progress and get feedback  
5. ✅ **Review and Merge** – Integrate changes and mark as done

![Workflow Overview]()

This ensures every step is **visible, reviewed, and reproducible**.

---

## ⚙️ Step-by-Step Workflow

### 1️⃣ Propose Ideas

> *All workflows begin with a discussion.*

- The maintainer (admin) creates a new **Discussion** in the [“Discussion” category](https://github.com/orgs/rcs-group1-wise2526/discussions/categories/discussion) for each milestone or major topic.  
- The maintainer posts the discussion link in **Slack**, tags all members, and defines a **time window** (e.g., 1 days).  
- All members share their input **directly in GitHub Discussions** (not in Slack) to keep everything **auditable and traceable**.

**Expected outcomes:**
- A clearly defined plan or methodology  
- Time estimates and workload  
- Subtasks and responsible members  

Once consensus is reached, the maintainer:
1. Summarizes decisions in the discussion  
2. Converts results into [**backlog items (a planned task awaiting implementation)**](https://github.com/rcs-group1-wise2526/docs/blob/main/images/backlog_mark.png) 
3. Assigns tasks to members in the [**Project board**](https://github.com/orgs/rcs-group1-wise2526/projects/1)

---

### 2️⃣ Convert Discussion → Backlog Item(maintainers only)

> *Each decision becomes a structured task.*

- Create one **Backlog** per subtask (title, description, estimate, assignee).  
- The Backlog is tracked in the **Project board**.

**Example:**  
- `#12 – Write Introduction (2 pts)` → @Alice  
- `#13 – Analyze Results (3 pts)` → @Lu

---

### 3️⃣ Start Working (Branch & Draft PR)

> *Each backlog item should have its own branch.*

- From the Project card, create a **branch** and start work.  
- Open a **Draft Pull Request (PR)** early to make progress visible.  
- When finished, click **Ready for review**.

👉 Detailed steps and Git commands: **[Branch-Creation-Guide](Branch‐Creation‐Guide)**

---

### 4️⃣ Review and Merge

> *Every change must go through review.*

- All PRs require at least one review approval.  
- The `main` branch is **protected**, any attempt to push directly to it will **fail**.  
- After merge, the Project card moves to **Done** automatically; the branch can be deleted.

**Why:** This prevents diverging commits, frequent merge conflicts, and accidental overwrites, and keeps history clean and auditable.

---

## 📚 Reference Pages

- **[Branch-Creation-Guide](Branch-Creation-Guide)** — Create, switch, and sync branches safely  
- **[Discussion-Template](Discussion-Template)** — Template for proposing ideas/methods  
- **[PR-Review-Checklist](PR-Review-Checklist)** — What to check before approving  
- **[Project-Board-Setup](Project-Board-Setup)** — Backlog fields, statuses, estimates

