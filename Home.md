<div align="center">

<img src="https://raw.githubusercontent.com/haniyousrii18/MARJEA/main/frontend/public/icons/icon-192.png" alt="Marjea logo" width="96">

# Marjea | مرجع

### A patient-owned health history and visit-preparation app

**سجلك الصحي منظَّم، وزيارتك جاهزة**

[![CI](https://github.com/haniyousrii18/MARJEA/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/haniyousrii18/MARJEA/actions/workflows/ci.yml)
[![CodeQL](https://github.com/haniyousrii18/MARJEA/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/haniyousrii18/MARJEA/actions/workflows/codeql.yml)
![React](https://img.shields.io/badge/React-19-61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-22.12%2B-339933)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%2B-336791)

[**Get started**](Getting-Started) · [**Features**](Features) · [**Screens**](Screens) · [**Architecture**](Architecture) · [**Security**](Security-and-Privacy)

</div>

> **Academic graduation prototype.** All data is synthetic. Marjea is not a medical device, is not clinically validated and is not ready for real patient data. See [Limits and disclaimer](Limits-and-Disclaimer).

## The idea

A patient's history is usually scattered between clinics, papers and memory. Marjea puts the record with the **patient**: organise it, prepare for a visit, and share **only what you choose** with any doctor.

<table><tr><td width="20%" align="center">📝<br><b>1. Record</b><br><sub>symptoms, medicines, documents</sub></td><td width="20%" align="center">🕒<br><b>2. Review</b><br><sub>everything on one timeline</sub></td><td width="20%" align="center">📋<br><b>3. Prepare</b><br><sub>build a visit summary</sub></td><td width="20%" align="center">✅<br><b>4. Approve</b><br><sub>you decide what is in it</sub></td><td width="20%" align="center">🔗<br><b>5. Share</b><br><sub>temporary, revocable QR link</sub></td></tr></table>

The clinician opens the link and reads the approved summary. No account or app is needed.

<table>
<tr>
<td width="50%" align="center"><a href="https://raw.githubusercontent.com/haniyousrii18/MARJEA/main/docs/design/screens/English/06%20Home%20-%20EN%20%28light%29.png"><img src="https://raw.githubusercontent.com/haniyousrii18/MARJEA/main/docs/design/screens/English/06%20Home%20-%20EN%20%28light%29.png" alt="Today" width="100%"></a><br><sub><b>Today</b></sub></td>
<td width="50%" align="center"><a href="https://raw.githubusercontent.com/haniyousrii18/MARJEA/main/docs/design/screens/English/23%20Clinician%20view%20-%20EN%20%28light%29.png"><img src="https://raw.githubusercontent.com/haniyousrii18/MARJEA/main/docs/design/screens/English/23%20Clinician%20view%20-%20EN%20%28light%29.png" alt="What the clinician sees" width="100%"></a><br><sub><b>What the clinician sees</b></sub></td>
</tr>
</table>

## Principles

| Principle | What it means |
|---|---|
| **The patient decides** | Nothing is saved or shared without confirmation. |
| **Suggestions are not facts** | AI readings and drafts stay visibly unconfirmed until the patient confirms them. |
| **Traceable** | Items show where they came from. |
| **Honest states** | "Not recorded" never reads as "absent"; a feature that is off says so. |
| **Not a doctor** | It never diagnoses, prescribes or changes a dose. |
| **Bilingual** | Arabic (right-to-left) first, English fully supported. |

## Explore the wiki

| Page | What you find there |
|---|---|
| [Getting Started](Getting-Started) | Install and run on Windows, step by step, plus troubleshooting |
| [Features](Features) | What works today and what does not |
| [Screens](Screens) | Screen gallery in English and Arabic |
| [Architecture](Architecture) | Components, key decisions, project layout |
| [Data Model](Data-Model) | Main tables and migrations |
| [API Reference](API-Reference) | REST endpoints at a glance |
| [Security and Privacy](Security-and-Privacy) | Ownership, sharing, AI boundaries |
| [Testing and CI](Testing-and-CI) | Test suites and the pipeline |
| [Limits and Disclaimer](Limits-and-Disclaimer) | What still has to be done before real use |

<div dir="rtl">

## نبذة بالعربي

**مرجع** تطبيق ويب يجمع فيه المريض تاريخه الصحي ويرتبه، ويجهز ملخصًا لزيارة الطبيب، ويشارك ما يختاره فقط برابط QR مؤقت يمكن إلغاؤه. المشروع نموذج أكاديمي ببيانات وهمية، وليس بديلًا عن الطبيب.

</div>
