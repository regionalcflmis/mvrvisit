# MoneyWise CFL & Session Monitoring — Apps Script Project

Ye repo Google Apps Script project (MoneyWise CFL Monitoring) ka source code hai.
GitHub Actions ke through automatically deploy hota hai — code file manually
copy-paste / upload karne ki zaroorat nahi.

## Repo se pehli baar push kaise karein

Ye zip aapke GitHub repo (`https://github.com/regionalcflmis/mvrvisit`) ke liye
hi taiyar kiya gaya hai (`git remote` already set hai). Zip extract karne ke
baad, us folder ke andar terminal khol kar sirf ye chalayein:

```bash
git push -u origin main
```

Agar GitHub login/permission maange to apna GitHub username aur ek
Personal Access Token (password ki jagah) use karein.

Agar `mvrvisit` repo pehle se khaali nahi hai (usme pehle se files/commits
hain), to push se pehle ye karein:
```bash
git pull origin main --allow-unrelated-histories
# agar koi conflict aaye to usse resolve karke:
git push -u origin main
```

## Kaise kaam karta hai

Jab bhi aap `main` branch par push karte ho, `.github/workflows/deploy.yml`
workflow automatically:
1. `clasp` install karta hai
2. `src/` folder ka poora code Apps Script project (`scriptId` — `.clasp.json`
   me set hai) me push kar deta hai

## ⚠️ Pehli baar setup (sirf ek baar karna hai)

GitHub Actions ko Apps Script me push karne ke liye ek login token chahiye
hota hai (`clasp login` se milta hai). Ye token humesha aapke computer par
generate hota hai, fir GitHub Secret me daala jata hai — is se GitHub Actions
ko bina baar-baar login kiye push karne ki permission mil jaati hai.

### Step 1 — Apne computer par clasp login karo (ek hi baar)
```bash
npm install -g @google/clasp
clasp login
```
Ye browser me Google login khol dega. Login karne ke baad ek file ban jaayegi:
- Mac/Linux: `~/.clasprc.json`
- Windows: `C:\Users\<aapka-naam>\.clasprc.json`

### Step 2 — Us file ka content copy karo
```bash
cat ~/.clasprc.json
```
Poora JSON output copy kar lo.

### Step 3 — GitHub repo me Secret add karo
1. Apni GitHub repo kholo → **Settings** → **Secrets and variables** → **Actions**
2. **New repository secret** par click karo
3. Name: `CLASPRC_JSON`
4. Value: Step 2 wala poora JSON paste kar do
5. **Add secret**

Bas — ab jab bhi aap `git push origin main` karoge, code automatically
Apps Script project me chala jayega. Github Actions tab me (repo → **Actions**)
progress dekh sakte ho.

## Apps Script project connect

`.clasp.json` me pehle se ye Script ID set hai:
```
1PHS9DHYByc5gVZ0nOJ5WnZzOBeiPrTgjj-229OP26cRhA7HIo8qmUgJU
```
Agar ye same Apps Script project hai jisme aap deploy karna chahte ho, to
kuch badalne ki zaroorat nahi. Agar naya/dusra project use karna hai to
`.clasp.json` me `scriptId` badal dena.

## Folder structure
```
.clasp.json              → clasp config (scriptId, rootDir)
.github/workflows/deploy.yml  → auto-deploy workflow
src/                      → saara Apps Script code (.gs + .html + appsscript.json)
```

## ⚠️ Missing files — pehle inhe add karo

Aapne jo files bheji thin, unme se ye files upload nahi ho paayi (list me
naam tha lekin actual content missing tha):

- `SubmissionService.gs`
- `ReportService.gs`
- `VERSION.txt`
- `README_HINDI.md`

`SubmissionService.gs` aur `ReportService.gs` core files lagti hain (submit
flow, PDF/Excel generation) — Config.gs, FollowupService.gs, DriveService.gs
me inke functions reference ho rahe hain (jaise submit ke baad
`notifyAdminsOfSubmission_`, `saveSubmissionBackup_`, `buildCflDefinition_`
use karne wale submit handlers). Ye 2 files bina deploy adhura rahega.

Inhe dobara upload kar dijiye, main unhe bhi `src/` me daal kar commit ke
liye ready kar dunga.
