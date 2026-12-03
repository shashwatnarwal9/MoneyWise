<div align="center">

# 🧾 MoneyWise

### Split bills by snapping a photo

Take a picture of any bill. AWS reads the shop, the total and every item, splits it across your group,<br/>
and keeps a running tally of who owes whom: **fully serverless**, practically free at hostel scale.

[![AWS](https://img.shields.io/badge/AWS-Serverless-FF9900?logo=amazonwebservices&logoColor=white)](#-aws-services)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](src/app.py)
[![IaC](https://img.shields.io/badge/IaC-AWS%20SAM-232F3E)](template.yaml)
[![Region](https://img.shields.io/badge/Region-ap--south--1%20(Mumbai)-informational)](#-run-it-yourself)
[![Tests](https://img.shields.io/badge/tests-passing-brightgreen)](#-testing)

**[🔗 Live app](https://dw0ogipq37qsd.cloudfront.net/)** · [Source code](https://github.com/shashwatnarwal9/MoneyWise) · [Backup link](https://wwvnnl82j1.execute-api.ap-south-1.amazonaws.com/) · [How it works](#-how-it-works) · [Run it yourself](#-run-it-yourself) · [API](#-api-reference)

| Group | Split by item | History |
|:---:|:---:|:---:|
| <img src="docs/screenshots/group.png" width="230" alt="Group view"/> | <img src="docs/screenshots/split-by-item.png" width="230" alt="Split by item"/> | <img src="docs/screenshots/history.png" width="230" alt="History"/> |

</div>

---

## 📑 Contents

- [The problem](#-the-problem)
- [Features](#-features)
- [How it works](#-how-it-works)
- [AWS services](#-aws-services)
- [Cloud computing concepts](#-cloud-computing-concepts)
- [How the money is split](#-how-the-money-is-split)
- [Project structure](#-project-structure)
- [Run it yourself](#-run-it-yourself)
- [API reference](#-api-reference)
- [Testing](#-testing)
- [Cost](#-cost)
- [Limitations and future work](#-limitations-and-future-work)
- [Team](#-team)

---

## 💡 The problem

Roommates and friends share bills all the time: canteen meals, groceries, trips, auto rides. Typing every bill into an app is tedious, so people stop doing it and lose track of who owes whom. And most apps can't handle the everyday case where *one person had the dosa, another the paratha, and everyone shared the samosas*.

**MoneyWise removes the typing.** Take a photo, and about 3 seconds later the total and items appear, ready to split.

## ✨ Features

| | Feature | What it does |
|:---:|---|---|
| 📷 | **Scan or upload a bill** | Take a photo or pick one from the gallery. The shop name, date and total are read automatically. |
| 🧾 | **Split by item** | Every item on the bill is read too. Tap who had what; shared items are split between those people, and tax is shared in proportion. |
| ⚖️ | **Equal or unequal split** | Split equally, or unequally by ₹ amount or by parts (2 = double share). |
| 💸 | **Who owes whom** | Balances are reduced to the fewest payments. *Settle* records a payment. |
| 👥 | **Multiple groups** | Be in many groups (room, trip, office), each with its own members. |
| 🕘 | **History** | Every bill from all your groups, newest first, with bill photos. |
| ✍️ | **Manual entry** | Type an amount for things without a bill. |
| 🗑️ | **Delete** | Delete a bill (and its photo), or a whole group for everyone. |
| 📱 | **Phone first** | Works in any phone browser over HTTPS, with dark mode. |

## 🔧 How it works

![MoneyWise AWS architecture](docs/architecture.png)

What happens when you scan a bill:

1. **Load page:** CloudFront serves the website from S3 over HTTPS.
2. **Create:** the app calls `POST /expenses`. `create_expense` saves the bill in DynamoDB as *processing* and returns a one-time upload link (a **presigned URL**, valid for 5 minutes).
3. **Upload:** the phone shrinks the photo to about 2000 px and uploads it **straight to S3**. It never passes through a server.
4. **Event:** S3 fires an `ObjectCreated` event, which starts `process_bill`. Nothing polls S3: this is the **event-driven** part.
5. **Read:** `process_bill` sends the photo to **Textract** (`AnalyzeExpense`), which returns the shop, date, total and line items. If the account can't use Textract yet, the same function automatically uses **Rekognition** (`DetectText`) and rebuilds the bill's rows itself.
6. **Save and show:** the result is saved on the bill in DynamoDB. The page refreshes every 1.5 s while a bill is processing, and `get_group` returns the bills, balances and who-pays-whom.

> **Note:** Textract is currently waiting on AWS account verification, so bills are read by Rekognition for now. The code switches back to Textract on its own once the account is verified. No redeploy needed.

## 🧩 AWS services

| Service | Used for |
|---|---|
| 📷 **Scan or upload a bill** | *Take photo* opens the camera, *Upload photo* picks from your gallery. The total, shop name and date are read automatically. |
| 🧾 **Split by item** | The individual items on the bill are read too. Tap who had what; shared items are split between those people, and tax is shared fairly. |
| ⚖️ **Equal or unequal split** | Split equally between chosen people, or unequally by ₹ amount or by parts (2 = double share). |
| 💸 **Who owes whom** | Balances are simplified into the fewest payments. *Settle* records a payment. |
| 👥 **Multiple groups** | Be in many groups (room, trip, office), each with its own members. Switch from the dropdown. |
| 🕘 **History** | Every bill from all your groups, newest first, with bill photos. |
| 🏷️ **Discount** | Got a coupon or a discount not printed on the bill? Tap *add discount* on any bill and type ₹50 or 10%. The new total and everyone's share update instantly; the scanned total stays visible, struck through. |
| ✍️ **Manual entry** | Type an amount for things without a bill. |
| 🗑️ **Delete** | Delete a bill (and its photo), or a whole group for everyone (type its code to confirm). |
| 📱 **Phone first** | Works in any phone browser over HTTPS. Dark mode supported. Typed drafts survive switching tabs. |

## How it works

```mermaid
flowchart LR
    phone["📱 Phone browser"]

    subgraph AWS["AWS (ap-south-1, Mumbai)"]
        cdn["CloudFront<br/>(HTTPS)"]
        api["API Gateway<br/>(HTTPS)"]
        web["S3<br/>website"]
        create["λ create_expense"]
        bills["S3<br/>bill photos"]
        process["λ process_bill"]
        ocr["Textract<br/>(Rekognition fallback)"]
        db[("DynamoDB")]
        read["λ get_group"]
        logs["CloudWatch Logs"]
    end

    phone -- "page" --> cdn --> web
    phone -- "1 · new bill" --> api --> create --> db
    create -. "upload link" .-> phone
    phone -- "2 · upload photo" --> bills
    bills -- "3 · upload event" --> process
    process --> ocr
    process -- "4 · total, items" --> db
    phone -- "5 · refresh" --> api --> read --> db
    process -.-> logs
```

Step by step, when you scan a bill:

1. **Create:** the page asks the API for a new bill. `create_expense` saves it in DynamoDB as *processing* and returns a one-time upload link (a *presigned URL*, valid 5 minutes).
2. **Upload:** the phone shrinks the photo to about 2000 px and uploads it straight to S3. It never passes through a server.
3. **Event:** S3 fires an *ObjectCreated* event, which starts `process_bill`. This is the **event-driven** part: nothing polls S3.
4. **Read:** `process_bill` sends the photo to **Textract** (`AnalyzeExpense`), which returns the shop, date, total and line items, and saves them on the bill. *Right now Textract is waiting on AWS account verification, so the same function automatically uses **Rekognition** (`DetectText`) and rebuilds the bill's rows itself. It switches back to Textract on its own once the account is verified.*
5. **Show:** the page refreshes every 1.5 s while a bill is processing. `get_group` returns the bills, balances and who-pays-whom.

## AWS services used

| Service | Used for | Syllabus topic |
|---|---|---|
| **AWS Lambda** (Python 3.12) | 8 small functions, all in [`src/app.py`](src/app.py) | Serverless computing, FaaS |
| **Amazon API Gateway** (HTTP API) | HTTPS entry point for the API and website; rate-limited to 10 req/s (burst 40), with a backup link to the site | Managed APIs |
| **Amazon S3** | Website hosting and private bill photo storage (photos auto-delete after 1 year) | Cloud object storage |
| **Amazon Textract** | Reads total, shop, date and line items from bill photos (built in; active once AWS verifies the account) | AI / ML as a service |
| **Amazon Rekognition** | Reads the bills today, while Textract is unavailable on the account | AI / ML as a service |
| **Amazon DynamoDB** | All bills and group members in one on-demand table | NoSQL database |
| **Amazon CloudWatch** | Logs from every function, including what was read from each bill | Monitoring |
| **AWS IAM** | Separate least-privilege role for every function | Identity and access management |
| **AWS SAM / CloudFormation** | The whole setup is defined in one file: [`template.yaml`](template.yaml) | Infrastructure as Code |
| **Amazon CloudFront** | CDN in front of the website: HTTPS and fast loading from Indian edge locations | Content delivery |

<details>
<summary><b>The 8 Lambda functions</b></summary>

| Function | Trigger | Job |
|---|---|---|
| `create_expense` | `POST /expenses` | Save a new bill; return a photo upload link, or save a typed amount directly |
| `process_bill` | S3 upload event | Read the photo with Textract (or Rekognition), save the total and items |
| `get_group` | `GET /groups/{group}` | Return members, bills (with photo links), balances, who-pays-whom |
| `assign_items` | `POST /groups/{group}/expenses/{id}/items` | Save who had which item; recompute the split |
| `set_discount` | `POST /groups/{group}/expenses/{id}/discount` | Take ₹ or % off a bill; shares are recomputed from the new total |
| `delete_expense` | `DELETE /groups/{group}/expenses/{id}` | Delete one bill and its photo |
| `delete_group` | `DELETE /groups/{group}` | Delete a group: all bills, members and photos |
| `update_members` | `POST /groups/{group}/members` | Add or remove a person (atomic, so two phones can't overwrite each other) |

</details>

<details>
<summary><b>Data model (one DynamoDB table)</b></summary>

| `groupId` (partition key) | `expenseId` (sort key) | Other fields |
|---|---|---|
| `room-204` | `#meta` | `members` (set of names) |
| `room-204` | `1795717345914-39c5974d` | `payer`, `members`, `weights`, `total` (paise), `vendor`, `date`, `items`, `assign`, `status`, `photo` |

A bill ID starts with its creation time in milliseconds, so bills sort newest-first for free. All money is stored as whole **paise** (₹330.75 → `33075`), so there are no rounding errors.

</details>

## 🎓 Cloud computing concepts

| Concept | Where it shows up in MoneyWise |
|---|---|
| **Serverless / FaaS** | No servers or containers: 7 Lambda functions run only when called and scale automatically |
| **Event-driven architecture** | The S3 upload event, not the client, starts bill processing |
| **AI/ML as a service** | Receipts read by Textract and Rekognition through an API, with no model training |
| **Pay-per-use elasticity** | Lambda, API Gateway, DynamoDB on-demand, Textract and Rekognition all bill per request |
| **Content delivery** | CloudFront serves the site over HTTPS from edge locations |
| **Infrastructure as Code** | Every resource, route and permission in [`template.yaml`](template.yaml); deployed with one command |
| **Security by design** | Least-privilege IAM roles, a private photo bucket reached only via presigned URLs, input validation, API throttling, automatic deletion of old photos |
| **Observability** | Every extraction and failure logged to CloudWatch |

## 💰 How the money is split

- **Equal:** ₹100 among 3 people → ₹33.34, ₹33.33, ₹33.33. Leftover paise are handed out one by one, so shares always add up exactly.
- **Unequal:** each person gets a *weight* (their ₹ amount or their parts), and the total is shared in that ratio.
- **By item:** each person's weight is the total of the items they had (a shared item is split evenly between its people). The **bill total, including tax and service charge, is shared in that ratio**, so everyone pays tax only on what they ate.
- **Who owes whom:** net balances (paid − owed) are reduced to the fewest payments by matching the biggest debtor with the biggest creditor. A group of *n* people needs at most *n − 1* payments.

> **Worked example: canteen bill, ₹330.75 (items ₹315 + 5% GST ₹15.75)**
>
> | Item | Price | Who had it |
> |---|---:|---|
> | Masala Dosa | ₹120 | Asha |
> | Paneer Paratha | ₹70 | Ben |
> | Cold Coffee | ₹80 | Asha |
> | Samosa | ₹45 | Asha, Ben, Chen |
>
> Item totals: Asha ₹215, Ben ₹85, Chen ₹15, so the ₹330.75 is shared 215 : 85 : 15.<br/>
> **Asha ₹225.75 · Ben ₹89.25 · Chen ₹15.75**, adding up to exactly ₹330.75.

## 📁 Project structure

```
MoneyWise/
├── template.yaml          # every AWS resource (SAM / CloudFormation)
├── deploy.ps1             # one-command deploy + website upload
├── src/
│   └── app.py           # all 8 Lambda functions + the splitting logic
├── web/
│   └── index.html       # the entire website (one file, no frameworks)
├── test_app.py          # tests for reading bills, splitting and balances
├── tests/bills/         # Rekognition output of real bills, used by the tests
└── docs/
    ├── architecture.png # architecture diagram
    └── screenshots/     # images used in this README
```

## 🚀 Run it yourself

**Prerequisites:** an AWS account, [AWS CLI](https://aws.amazon.com/cli/), [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html), Python 3, Windows PowerShell.

**0. Get the code:**
```powershell
git clone https://github.com/shashwatnarwal9/MoneyWise.git
cd MoneyWise
```

**1. Create an access key.** In the AWS Console: IAM → Users → Create user → attach **AdministratorAccess** → Security credentials → Create access key → *CLI*.

**2. Log in from your PC:**
```powershell
aws configure          # paste the key; region: ap-south-1
```

**3. Deploy everything** (about 3 minutes the first time):
```powershell
powershell -ExecutionPolicy Bypass -File .\deploy.ps1
```
The script runs `sam deploy`, writes the API URL into `web/config.js`, uploads the website to S3 and prints the `Site:` link.

**4. Try it.** Open the printed link on your phone, make up a group code (e.g. `room-204`), add names and scan a bill.

**5. Add CloudFront (one time, in the console).** CloudFront → *Create distribution*:
- *Single website configuration*, name `moneywise`
- Origin type **Other**; origin domain = the `WebsiteUrl` output without `http://` (e.g. `moneywise-websitebucket-xxxx.s3-website.ap-south-1.amazonaws.com`)
- *Customize origin settings* → Protocol **HTTP only** (the S3 website endpoint has no HTTPS); recommended cache settings
- Security: *Do not enable security protections* (WAF costs extra) → *Create distribution*

After 5–15 minutes the `xxxx.cloudfront.net` link works, and `deploy.ps1` prints it as the `Site:` link from then on.

<details>
<summary><b>Troubleshooting</b></summary>

| Problem | Fix |
|---|---|
| `AccessDenied` on the website bucket policy | S3 → *Block Public Access settings for this account* → untick the two "bucket policies" boxes, then deploy again. |
| `explicit deny in a service control policy` | The account belongs to an organization (e.g. a college account) that blocks these services. Use a personal AWS account. |
| Bills read by Rekognition instead of Textract | New accounts often can't use Textract until AWS verifies them. Nothing to change: Textract is used automatically once it works. |
| `Your account must be verified before you can add new CloudFront resources` | Seen when CloudFormation creates the distribution on a new account. Creating it in the console (step 5) worked for us; otherwise open an AWS Support case (*Account and billing → Other Account Issues*). The API Gateway link works meanwhile. |

</details>

**Tear down:** in CloudFront, *Disable* then *Delete* the distribution; empty both S3 buckets; then run `sam delete --stack-name moneywise`.

## 📡 API reference

Base URL: `https://<api-id>.execute-api.ap-south-1.amazonaws.com`. All bodies are JSON. Money is in **paise** in responses and **rupees** in requests.

| Method | Path | Body | Result |
|---|---|---|---|
| `GET` | `/groups/{group}` | | members, bills, balances, settlements |
| `POST` | `/expenses` | `{group, payer, members, weights?, amount?, note?}` | no `amount`: returns `uploadUrl` for the photo |
| `POST` | `/groups/{group}/expenses/{id}/items` | `{assign: [["Asha"], ["Ben","Chen"], …]}` | one list of names per item |
| `DELETE` | `/groups/{group}/expenses/{id}` | | deletes the bill and its photo |
| `POST` | `/groups/{group}/expenses/{id}/discount` | `{discount: "50"}` or `{discount: "10%"}` | `"0"` removes it; must be less than the bill total |
| `POST` | `/groups/{group}/members` | `{add: "Name"}` or `{remove: "Name"}` | |
| `DELETE` | `/groups/{group}` | | Deletes the whole group |

The API is rate-limited to 10 requests/second (burst 40) to protect against runaway bills.

## 🧪 Testing

```powershell
python test_app.py
```

Tests the logic that matters most, without needing AWS:

- reading amounts like `Rs. 1,234.50`, and picking the grand total over the subtotal
- extracting items from both Textract and Rekognition output (using the real layout of a scanned bill)
- equal, unequal and item-wise splits always adding up to the exact paisa
- balances and settle-up reaching zero
- three real restaurant bills that were once read wrong (wrong shop name, ₹980 instead of ₹4,163, cut-off item names, missing date)
- discounts in ₹ and %, rounding to the paisa
- rejecting bad input (negative amounts, empty item assignments, wrong group codes, discounts bigger than the bill)

## 💸 Cost

Within the AWS Free Tier, a hostel group's usage costs close to nothing:

| Service | Typical monthly use | Cost |
|---|---|---|
| Lambda, API Gateway, DynamoDB, S3 | a few thousand requests | Free tier |
| Textract / Rekognition | about 1 page per bill | ~₹1 per bill after the free tier |
| CloudFront | a few hundred page loads | Free tier |

> **Tip:** set a **zero-spend budget** (AWS Console → Budgets) to get an email if anything ever costs money.

## 🚧 Limitations and future work

- **No login.** Anyone with a group code can see and edit that group. Pick a code that's hard to guess.
- **History is per device:** it lists the groups opened on that phone or browser.
- **Rekognition reads at most 100 words per call.** When a bill hits that limit (long bills, watermarks), the photo is re-read in 4 horizontal bands so the Grand Total isn't lost. A very long bill (more than about 400 words) can still lose rows; Textract has no such limit.
- **Totals:** *Grand Total / Net Amount / Total Amount* win over a plain *Total*, and *Sub Total* / *Total Qty* lines are ignored. If the bill has no total label, the biggest amount is used.
- **Item detection is best effort** on crumpled or blurry bills. You can always fall back to an equal or unequal split.
- **Polling** refreshes every 1.5 s while a bill is processing; push updates with API Gateway WebSockets are a future improvement.
- **HTTPS:** S3 website hosting is HTTP-only and phone browsers refuse plain HTTP, so the site is served over HTTPS by CloudFront (origin: the S3 website endpoint, origin protocol HTTP only). The distribution was created in the console; the API Gateway link serves the same site as a backup. Moving CloudFront into `template.yaml` is planned once the account allows it.

## 👥 Team

Cloud Computing project, **Thapar Institute of Engineering and Technology, Patiala**, submitted to **Dr. Anil Singh** (November 2026).

| Member | Roll no. | Responsibility |
|---|---|---|
| **Shashwat Narwal** | 1024240045 | Storage, delivery and security: S3, CloudFront, IAM |
| **Mohd Arham** | 1024240051 | API, compute and database: API Gateway, Lambda, DynamoDB |
| **Kartik Goel** | 1024240091 | AI, monitoring and IaC: Textract, Rekognition, CloudWatch, SAM |
