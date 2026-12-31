# mulesoft-c4e-ai-reviewer-plugin

# MuleSoft C4E AI Code Reviewer — Anypoint Studio Plugin

A lightweight **Anypoint Studio Plugin** that brings automated **AI-powered C4E Code Reviews** directly into your MuleSoft IDE. With one click, developers can scan Mule 4 projects (`.xml`, `.dwl`, `.yaml`) against centralized C4E governance rules, generate an interactive HTML report inside Studio, and track compliance on a live Governance Dashboard.

---

## Features

* **One-Click Code Reviews:** Run reviews from the top **C4E Reviewer** menu or by right-clicking any Mule project in Package Explorer.
* **Automatic Secret Masking:** Automatically masks `password` and `client_secret` values locally before sending files for review.
* **Hybrid Governance Engine:** Combines deterministic checks (security, error handling, naming, required files) with AI semantic analysis.
* **Interactive HTML Report:** Opens right inside Anypoint Studio with severity filters (**Critical**, **Major**, **Minor**, **Waived**), keyword search, and exact recommended fixes.
* **Live Governance Dashboard:** Tracks total reviews, clean pass rates, failed quality gates, and active rule waivers.

---

## Repository Contents

```text
.
├── com.org.c4e.reviewer_1.0.1.jar   # Ready-to-install Anypoint Studio plugin JAR
└── README.md                        # Installation & usage guide
```

---

## Prerequisites

* **Anypoint Studio 7.x** (Java 17 runtime)
* A **Mule 4 project** open in your workspace (containing `mule-artifact.json`)
* Your team's **C4E Review Server URL** and **X-API-Key**

---

## Step 1: Install the Plugin (`dropins` Folder)

1. **Download the Plugin JAR**
   Download `com.org.c4e.reviewer_1.0.1.jar` from this repository.

2. **Close Anypoint Studio completely**
   Make sure Anypoint Studio is not running before adding the plugin.

3. **Copy the JAR into Anypoint Studio's `dropins` folder**
   Locate your Anypoint Studio installation directory and paste the JAR into the `dropins` folder (create the `dropins` folder if it does not already exist):

   * **Windows:**
     ```text
     C:\AnypointStudio\dropins\com.org.c4e.reviewer_1.0.1.jar
     ```
   * **macOS:**
     ```text
     /Applications/AnypointStudio.app/Contents/Eclipse/dropins/com.org.c4e.reviewer_1.0.1.jar
     ```
   * **Linux:**
     ```text
     /opt/AnypointStudio/dropins/com.org.c4e.reviewer_1.0.1.jar
     ```

   *(If upgrading from an older version, delete any previous `com.org.c4e.reviewer_*.jar` files from `dropins` first.)*

4. **Launch Anypoint Studio with `-clean -refresh` (First Time Only)**
   Starting Studio once with `-clean -refresh` ensures Eclipse OSGi detects and loads the new plugin cleanly:

   * **Windows (Command Prompt):**
     ```cmd
     "C:\AnypointStudio\AnypointStudio.exe" -clean -refresh
     ```
   * **macOS (Terminal):**
     ```bash
     /Applications/AnypointStudio.app/Contents/MacOS/AnypointStudio -clean -refresh
     ```

5. **Verify Installation**
   In Anypoint Studio, confirm **C4E Reviewer** appears in the top menu bar (or check **Help -> About Anypoint Studio -> Installation Details -> Plug-ins** and filter for `c4e`).

---

## Step 2: Configure Preferences in Anypoint Studio

1. Open **Window -> Preferences -> C4E AI Reviewer** *(macOS: **Anypoint Studio -> Settings -> C4E AI Reviewer**)*.
2. Enter the server details:
   * **Review Server URL:** `https://mule-c4e-reviewer-backend.onrender.com/api/v1/review`
   * **X-API-Key:** `<Enter your C4E API Key>` (OPTIONAL AS AI IS NOT INTEGRATED)
3. Click **Apply and Close**.

---

## Step 3: Run Your First AI Code Review

1. Open a Mule 4 project in Package Explorer.
2. Start the review using either option:
   * Top Menu: **C4E Reviewer -> Run AI Code Review...**
   * Right-Click Menu: Right-click your Mule project -> **Run C4E AI Code Review...**
3. Enter your **Developer Name** and **Developer Email**, select the Mule project, and click **OK**.
4. **View Your Report:**
   * The interactive HTML report opens automatically in an Anypoint Studio tab.
   * A local copy is saved in your project at:
     ```text
     <your-mule-project>/review-reports/<api-name>-c4e-report.html
     ```
5. **View Live Governance Metrics:**
   Open the **C4E Governance Dashboard** in your browser:
   `https://mule-c4e-reviewer-backend.onrender.com/dashboard`

> **Note:** If the backend is hosted on a free cloud tier, the very first review after 15 minutes of inactivity may take **30–60 seconds** while the server wakes up. Subsequent reviews run in just a few seconds.

---

## Optional: Requesting Approved Rule Waivers

If a specific Mule API has a C4E-approved exception for a rule, add a `.c4e-waivers.yaml` file to the root of that Mule project:

```yaml
waivers:
  - rule_id: SEC-001
    file: "src/main/resources/local.yaml"
    approved_by: "C4E Lead"
    ticket_id: "C4E-1042"
    expires_on: "2027-06-30"
    reason: "Local mock configuration only; excluded from higher environments."
```

Active, non-expired waivers automatically downgrade matching findings to **WAIVED** so they do not block the quality gate.

---

## Troubleshooting

| Issue | Fix |
| :--- | :--- |
| **C4E Reviewer menu doesn't appear** | Close Studio, verify the `.jar` is directly inside `AnypointStudio/dropins/`, and launch once with `-clean -refresh`. |
| **HTTP 401 Unauthorized** | Check **Window -> Preferences -> C4E AI Reviewer** and verify your `X-API-Key` has no extra spaces. |
| **Report folder not visible in Studio** | Right-click your Mule project in Package Explorer and press **F5 (Refresh)**, then check `review-reports/`. |
| **First request takes ~45 seconds** | Normal cold-start wake-up on free cloud hosting; wait for the progress bar in the bottom-right corner of Studio to finish. |

## Data Persistence Note (Render Free Tier)

By default, the backend stores review history and dashboard metrics in a server:

* **Hosted on Render (Free Tier):** Render’s free web service uses an **ephemeral filesystem** and spins down after 15 minutes of inactivity. Whenever the service sleeps, restarts, or redeploys, the local SQLite database resets and previous days' dashboard entries are cleared.
