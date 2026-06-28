# Pathmate — Final Launch Setup

This is the only setup guide you need before going live. Follow it top to bottom.

---

## What changed in this final version

- **11 questions** (was 10): 9 multiple-choice + 2 open-text questions for richer matching signal
- **Open-text answers** for "what are you working on right now" and "what would annoy you in a partner" — these are gold for matching
- **LinkedIn + city fields** added to signup (both optional but useful)
- **Email validation** built in
- **Privacy line** under the form
- **Sheet workbench columns**: Status, Matched With, Date Contacted, Notes — turns your sheet into a real CRM
- **Better Apps Script**: server-side timestamp, error logging, auto-creates header row if missing

---

## Step 1 — Update your Google Sheet

Open your **Pathmate Signups** sheet.

### 1a. Replace row 1 with the new headers

Click cell **A1**. Then copy this entire line and paste into A1 (Sheets auto-fills across):

```
Timestamp	First Name	Email	Location	LinkedIn	Anything Else	Current Reality	Final Goal	Skill Area	Thinking Style	Obstacle	People Around	Need Most	What You Bring	Working On	Deal Breaker	Success Definition	Status	Matched With	Date Contacted	Notes
```

That's 21 columns (A through U).

### 1b. Delete any old test rows

Right-click row 2 → **Delete row**. Repeat for any other old rows. Your sheet should now have headers in row 1 and nothing else.

### 1c. Add a Status dropdown (highly recommended)

This makes manual matching much easier:

1. Click the **column R header** (Status) to select the whole column
2. **Data** menu → **Data validation** → **+ Add rule**
3. Apply to range: `R2:R` (already filled in)
4. Criteria: **Dropdown**
5. Add these options one by one:
   - `New` (color it blue)
   - `Reading` (yellow)
   - `Shortlisted` (orange)
   - `Matched` (green)
   - `Contacted` (light green)
   - `Paused` (grey)
6. Click **Done**

Now every signup row gets a tappable Status dropdown.

### 1d. Pin the header row

**View → Freeze → 1 row**. Header stays visible when scrolling.

---

## Step 2 — Update your Apps Script

Open your sheet → **Extensions → Apps Script**. Delete everything in the editor and paste this:

```javascript
// Pathmate signup webhook — final version
// Receives signup payload from the website and writes a row to the sheet.

function doPost(e) {
  const lock = LockService.getScriptLock();
  lock.tryLock(10000);  // prevent race conditions on concurrent submissions

  try {
    const data = JSON.parse(e.postData.contents);
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];

    // Ensure header row exists if sheet is brand new
    if (sheet.getLastRow() === 0) {
      sheet.appendRow([
        'Timestamp', 'First Name', 'Email', 'Location', 'LinkedIn', 'Anything Else',
        'Current Reality', 'Final Goal', 'Skill Area', 'Thinking Style', 'Obstacle',
        'People Around', 'Need Most', 'What You Bring', 'Working On', 'Deal Breaker',
        'Success Definition', 'Status', 'Matched With', 'Date Contacted', 'Notes'
      ]);
    }

    // Write the new signup row
    sheet.appendRow([
      data.timestamp || new Date().toISOString(),
      (data.firstName || '').slice(0, 60),
      (data.email || '').slice(0, 120),
      (data.location || '').slice(0, 80),
      (data.linkedin || '').slice(0, 250),
      (data.figuring || '').slice(0, 600),
      data.current_reality || '',
      data.final_goal || '',
      data.skill_area || '',
      data.thinking_style || '',
      data.obstacle || '',
      data.people_around || '',
      data.need_most || '',
      data.what_you_bring || '',
      (data.working_on || '').slice(0, 1000),
      (data.deal_breaker || '').slice(0, 600),
      data.success_definition || '',
      'New',  // default Status for new rows
      '',     // Matched With
      '',     // Date Contacted
      ''      // Notes
    ]);

    return ContentService
      .createTextOutput(JSON.stringify({ ok: true }))
      .setMimeType(ContentService.MimeType.JSON);

  } catch (err) {
    // Log the error so you can see it in Apps Script's Executions tab
    console.error('Pathmate webhook error:', err, e && e.postData && e.postData.contents);
    return ContentService
      .createTextOutput(JSON.stringify({ ok: false, error: String(err) }))
      .setMimeType(ContentService.MimeType.JSON);
  } finally {
    lock.releaseLock();
  }
}

// Sanity check — visit the URL in a browser to confirm the script is live
function doGet() {
  return ContentService
    .createTextOutput('Pathmate webhook is running.')
    .setMimeType(ContentService.MimeType.TEXT);
}
```

**Save** with Cmd/Ctrl+S.

### 2a. Redeploy (this is the step people miss)

The script changes don't take effect until you redeploy:

1. Click **Deploy** (top right) → **Manage deployments**
2. Click the **pencil icon** on your existing deployment
3. Under **Version**, select **New version**
4. Click **Deploy**

Your URL stays the same. ✅

---

## Step 3 — Test the full flow

1. Open `pathmate.html` in a browser (double-click it, or use your deployed Netlify URL)
2. Click **Find your thinking partner** to scroll to the onboarding
3. Go through all 11 questions:
   - Pick a choice on questions 1, 2 (and 3 if you picked "Learn a skill")
   - Fill in real text for the **Working On** and **Deal Breaker** questions
4. Fill in name, email, city, LinkedIn (optional), and the "anything else" field
5. Click **Find my thinking partner**
6. You should see the success screen
7. Switch to your Google Sheet — a new row should appear within 1–2 seconds with all 21 columns filled

### What to verify in the sheet

- ✅ Timestamp filled in
- ✅ Name, email, location, linkedin filled (if you provided them)
- ✅ All multiple-choice answers in their own cells
- ✅ Your "Working On" text in column O
- ✅ Your "Deal Breaker" text in column P
- ✅ **Status column = "New"** (filled automatically)

---

## Step 4 — Set up email notifications (highly recommended)

So you find out instantly when someone signs up:

1. In your sheet, **Tools → Notification settings → Edit notifications**
2. Notify me when: **Any changes are made**
3. Notify me with: **Email — right away**
4. Save

You'll get an email every time a row is added.

---

## Step 5 — Deploy publicly

1. **Rename** `pathmate.html` to `index.html` on your computer
2. Go to **[app.netlify.com/drop](https://app.netlify.com/drop)**
3. Sign up free if you haven't (Google or GitHub login, 30 seconds)
4. Drag `index.html` into the drop zone
5. You get a live URL: `something-something.netlify.app`
6. **Site settings → Change site name** → try `pathmate` (if available) or `pathmate-app`
7. Submit a real test signup from the live URL — check the sheet

---

## Step 6 — Custom domain (optional, ~£8/year)

If you want a real domain like `pathmate.co`:

1. Buy it on Namecheap or Porkbun (under £10/year for most TLDs)
2. In Netlify: **Domain settings → Add custom domain** → enter your domain
3. Netlify shows you DNS records to add at your registrar
4. HTTPS is automatic. Done in ~30 minutes total.

---

## Your daily workflow once live

When a signup arrives in your sheet:

1. **Read every column** — especially "Working On" and "Deal Breaker". These are where the real signal is.
2. **Set Status to "Reading"** while you think about it
3. **Add a Note** in column U with your first impression. Examples:
   - *"Career changer, hospitality → product. Wants someone also leaving traditional industries."*
   - *"Very early-stage, lacks direction. Needs partner who's slightly ahead but also exploring."*
4. **Reply within 24h** with a short personal email confirming you got their signup. Even just: *"Hey [name], I just read through your answers — really liked how honest you were about [specific thing]. I'm matching personally so it'll be a few days. Will be in touch."*
5. **Set Status to "Matched"** when you pair them. Fill **Matched With** column. Fill **Date Contacted**.

This is your product right now. You are the matching algorithm. Don't try to scale it before you've done it manually 30+ times.

---

## When you outgrow the spreadsheet

Around 200-300 signups, the spreadsheet starts feeling cramped. Signs you've outgrown it:

- You're spending more than 30 minutes finding good match candidates
- You're losing track of who you've contacted
- You want analytics like "how many signups by week, by goal"

When you hit that point: move to **Airtable** (free for 1,200 records, much better filtering) or **Supabase** (free tier with a real database). The Apps Script can keep writing to both during transition.

But honestly: don't move until you have to. The constraint of a spreadsheet keeps you focused on quality. Spreadsheet → 100 happy matches is a much better outcome than database → 1000 mediocre ones.

---

## Troubleshooting

**Form submits but no row appears in the sheet:**
- Check Apps Script execution log: open the Apps Script editor → click ⏱️ "Executions" in the left sidebar. Errors show up here.
- Most common cause: forgot to redeploy after changing code. Go to **Deploy → Manage deployments → pencil → Version: New version → Deploy**.

**Submit button spins forever:**
- The fetch request is hanging. Open browser dev tools (F12) → Network tab → submit again → look for the request to `script.google.com` and check its status.

**"Mixed Content" errors in browser console:**
- Your Netlify site is HTTPS, your Apps Script URL must also be HTTPS (it is by default — check you didn't accidentally change it to http://).

**Some columns are filled but others are empty:**
- The HTML form has a field name that doesn't match what the Apps Script expects. The setup above is verified correct — if you've manually changed field names, make sure they match in both files.

---

## Quick reference card

- **Live website**: `[your-netlify-url].netlify.app`
- **Signups sheet**: bookmark in your browser
- **Apps Script editor**: in your sheet → Extensions → Apps Script
- **To change a question**: edit the `questions` array in the HTML `<script>` block. If you add or rename a question, also update the Apps Script's `appendRow([...])` to write that field, AND add the column to your sheet.
- **Anthropic webhook URL** (yours, do not share): hardcoded in line 1948 of `pathmate.html`
