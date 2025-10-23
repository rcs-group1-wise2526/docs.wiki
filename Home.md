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

## Tips

### How to View Your Assigned Tasks

#### Method 1: GitHub Issues Dashboard (Recommended)

1. **Go to the Issues Dashboard**
   - Visit: https://github.com/issues/assigned
   - Or click on your profile icon → [**"Your issues"** in the dropdown menu](https://github.com/rcs-group1-wise2526/docs/blob/main/images/check_task.png)
   
2. **View Your Assignments**
   - You'll see all backlogs assigned to you

#### Method 2: GitHub Projects Board

1. **Access the [Project Board](https://github.com/rcs-group1-wise2526/docs/blob/main/images/check_my_task.png)**

2. **Filter by Assignee**
   - Use the filter option to show only items assigned to you
   - Check the **"Todo"** and **"In Progress"** columns

### Getting Notifications

To ensure you receive notifications when assigned to tasks:

1. **Watch the Repository**
   - Go to the repository page
   - Click **"Watch"** → Select **"All Activity"** or **"Participating and @mentions"**

2. **Enable Email Notifications**
   - Go to: https://github.com/settings/notifications
   - Ensure **"Participating, @mentions and custom"** is enabled for both:
     - ✅ on GitHub
     - ✅ Email
   - Verify your email address is confirmed
3. Monitor the Slack Channel
   - Regularly check the #project-updates channel in Slack
   - Project assignments and important updates will be posted there
   - Enable Slack notifications to stay informed

# ⚖️ Estimating Backlog Workload (Estimate Policy)

To ensure fairness and transparency in workload assessment, our team follows a structured approach to setting and reviewing backlog estimates.

## 🧩 Initial Estimation

When a new backlog item (task) is created, the maintainer (admin) assigns a provisional workload estimate based on the expected effort. This serves as a starting point for planning and iteration management.

**💡 Reason:** Before work begins, the actual amount of effort required is often uncertain. Therefore, the initial estimate represents the best available approximation at that time.

## 🔄 Post-Completion Review

After a task is completed, any team member may request a review of the workload estimate if they believe it does not accurately reflect the actual effort invested.

**To do so:**

1. Go to the **GitHub Discussions** section.
2. Open the **"Estimate Complaints"** category.
3. Create a new post briefly describing:
   - The issue number or title of the task
   - The current workload estimate
   - The reason you believe the estimate should be adjusted

## 🧠 Group Discussion and Adjustment

- The team will review and discuss each complaint collectively at an appropriate time.
- If the group reaches a consensus, the estimate will be updated according to the agreed-upon value.

## 🧑‍🏫 Escalation to Professor

If the group cannot reach agreement, the case will be escalated to the professor, who will make the final decision on the workload score. The professor's decision will be considered final and binding for that specific task.
