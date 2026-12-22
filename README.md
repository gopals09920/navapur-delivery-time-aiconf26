# AI Confluence 2026: Hackathon

**Indian Institute of Technology Guwahati (IITG)** · 20–27 December 2026  
*From Data to Decisions. From Models to Products.*

Enter solo or as a team of up to **three students**. Each team may invite **one executive mentor** for academic guidance.

| Organizing committee | Role |
| --- | --- |
| **Niraj Singh** | Event Head |
| **Sudarshana Ghoshal** | Lead, Operations, Media & Public Relations |
| **Kritika Mirpuri** | Event Anchor & Media Coordinator |
| **Komil Kantilal Parmar** | Coordinator, Technical Operations |
| **Niladri Roy** | Coordinator, Operations & Execution |

Visit the [hackathon portal](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/) for updates or email [event.aich@gmail.com](mailto:event.aich@gmail.com) for help.

---

# Navapur Food Delivery Time: Problem Statement

**In one line:** given the details of a food order, predict how many minutes it took to be delivered.

Submit through the [AI Confluence portal](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/submit). The deadline for both predictions and project details is **26 December 2026 at 10:00 am IST**.

---

## 1. The story

You're hungry. You open a food app, order a biryani, and the app says "Arriving in 32 minutes".

How did it come up with 32? It made a prediction from what it knew: where the restaurant is, where you live, what time it is, what you ordered, and who is bringing it.

In this competition, **you build the thing that makes that prediction.**

The orders come from Navapur, a busy Indian city that we made up. They were placed between October 2026 and January 2027. The city, its restaurants, its riders and its customers are all fictional, and the data is computer-generated.

## 2. What you have to do

Think of it as an exam with a question bank:

- **`train.csv` is the solved question bank.** It has 77,382 past orders *with* the answer (how long each one took). You learn from these.
- **`test.csv` is the exam paper.** It has 33,061 orders *without* the answer. You predict these.
- **`sample_submission.csv` is a template with placeholder predictions** that shows the format to submit in.

You study the solved orders, find out what makes a delivery fast or slow, and use that to fill in the answers for the unsolved ones.

## 3. What one order looks like

Here is a real row from `train.csv`, written out in words:

> On 21 January 2027 at 8:17 am, someone ordered **3 items** from a **Biryani** restaurant rated **4.6**. They paid **₹618** by **UPI**. An **18-year-old** rider rated **4.9** brought it on a **scooter**. It took **25 minutes**.

The row also has the map coordinates of the restaurant and the customer.

In the test file you get everything except the last part. **The 25 is what you predict.**

## 4. What each column means

| Column | In simple words |
|---|---|
| `id` | Unique order identifier. Keep it unchanged when submitting predictions. |
| `order_time` | When the customer placed the order, as logged by the partner's system |
| `restaurant_lat`, `restaurant_lon` | Where the restaurant is on the map |
| `cuisine` | The type of food, such as Pizza or South Indian |
| `restaurant_rating` | The restaurant's rating on the app |
| `drop_lat`, `drop_lon` | Where the food was delivered on the map |
| `items_count` | How many items were ordered |
| `order_value` | How much the customer paid, in ₹ |
| `payment_method` | How the customer paid |
| `rider_age` | The rider's age. It is sometimes missing. |
| `rider_vehicle` | What the rider was driving or riding |
| `rider_rating` | The rider's rating on the app at that time |
| `delivery_minutes` | **The answer.** Minutes from placing the order to it being marked delivered. Only in `train.csv`. |

**Latitude and longitude** are a place's address in numbers. Latitude says how far north it is, and longitude says how far east.

### Two things to know about this data

1. **It was merged from several delivery partners' systems.** Partners don't always record things the same way.
2. **Restaurant, rider and customer IDs were removed for privacy.** You won't find a name or ID for any of them.

So look closely at the data before you build anything.

## 5. How you are scored

Your score is the **RMSE** (root mean squared error). It tells you roughly how many minutes your predictions are off by. **Lower is better, and 0 would be perfect.**

To calculate it:

1. For each order, find the error: your prediction minus the real time.
2. Square each error.
3. Take the average of the squares.
4. Take the square root.

**Big mistakes hurt much more than small ones.** Compare two people who predict three orders each:

| | Errors (minutes) | Total error | RMSE |
|---|---|---|---|
| Asha | 5, 5, 5 | 15 | **5.0** |
| Ravi | 2, 3, 10 | 15 | **6.1** |

Both are off by 15 minutes in total, but Ravi scores worse because of one big miss.

**Approximate training-data benchmarks** (your leaderboard score may differ)

| Approach | RMSE |
|---|---|
| Predicting the same average time for every order | about 18.5 |
| The starter notebook | about 17.9 |

## 6. What you submit

Submit a CSV file with two columns and one row for every order in `test.csv`:

```
id,delivery_minutes
4,38.5
11,24.0
19,51.2
```

(These numbers only show the format.) Decimals are fine. Use the `id` values from `test.csv`, and don't skip any rows.

## 7. How the leaderboard works

The [leaderboard](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/leaderboard) shows your team’s best public RMSE. Search by team name or ID and choose Overall, On-campus or Online.

- **Public score.** About 30% of test orders count toward the score you see after each accepted upload.
- **Automatic selection.** The portal selects your two lowest public RMSEs across all days. If you have just one valid entry, it uses that entry.
- **Private score.** The remaining 70% of orders determine private RMSE. The better private score among the selected entries determines your predictive rank. Private rankings stay hidden until publication.

Your public rank can change on the private data. Set aside part of your training data to check how well your model works on unseen orders.

## 8. How to submit

1. Sign in with the account you used to register or join your team. Open the [Challenge page](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/problem-statement) and download the participant files.
2. Put `train.csv` and `test.csv` in the same folder as `starter_notebook.ipynb`. Run all cells in a Python notebook environment to create `submission.csv`.
3. Match the sample header exactly. Include every test ID once, with a numeric prediction in minutes. Do not add an index column, units or blank predictions.
4. The team leader opens [Submit Predictions](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/submit), chooses the CSV, confirms the fair-play declaration and clicks **Submit Predictions**. Check for **Submission Successful** and keep the submission ID.
5. On the same page, complete **Project Details**. Enter a project title, GitHub repository URL, Google Colab or Kaggle notebook URL, and a description of your method, discoveries and reproduction steps. Grant reviewers access, confirm both declarations and click **Submit project details**.

**Both parts are required by the same deadline.** A draft or CSV alone does not qualify for private ranking. Project updates do not use prediction attempts. Team members can view scores and submission history. Only the leader can submit or edit.

## 9. Screening and final ranking

Keep the code, settings and instructions needed to reproduce each selected prediction file. Failure to reproduce the selected score results in disqualification, and the next eligible team moves up.

- **On-campus IIT Guwahati teams.** The top seven eligible teams by private rank advance after review. Finalists present up to 15 slides. Private rank counts for 45%, discoveries and evidence for 25%, presentation clarity for 15% and Q&A for 15%.
- **Online IIT Guwahati teams.** Teams are evaluated separately. Private rank counts for 60%, discoveries and evidence for 25% and presentation clarity for 15%.
- **Non-IITG teams.** The top seven teams in the online category qualify for final evaluation under the [Non-IITG guidelines](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/non-iitg). Private rank counts for 65% and solution quality, feature engineering, discoveries and evidence for 35%. No presentation, slides, live demo or Q&A are required.

## 10. Important dates

All times are in Indian Standard Time (IST). See the [event timeline](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/timeline) for updates.

| Event | Date and time |
|---|---|
| Registration opens | 8 Dec 2026, 12:00 am |
| Problem statement and dataset release | 20 Dec 2026, 10:00 pm |
| Development phase | 20 Dec 2026, 10:00 pm to 26 Dec 2026, 10:00 am |
| Registration closes | 25 Dec 2026, 11:59 pm |
| Prediction and project submission deadline | 26 Dec 2026, 10:00 am |
| Preliminary screening | 26 Dec 2026, 10:00 am to 2:00 pm |
| Finalist announcements | 26 Dec 2026, 5:00 pm |
| Grand finale | 27 Dec 2026, 12:00 noon onward |

## 11. Eligibility and fair play

On-campus participation is reserved for IIT Guwahati students officially registered for AI Confluence 2026. Hackathon registration alone does not grant campus or main-event access. Students from other institutions may participate online using their institutional email address and roll number.

- Use one account and join only one team. Include your real name or roll number in your display name or team name.
- Each team may submit up to five valid prediction files per day. The allowance resets at midnight IST while submissions are open.
- You may explore test inputs, but you may not hand-label test rows or use external datasets.
- Pretrained models and AI coding assistants are allowed. You must be able to explain your code and findings.
- Public notebooks and discussions are welcome. Private sharing of code or predictions between teams is prohibited.

Read the [IIT Guwahati guidelines](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/guidelines) or the [Non-IITG guidelines and certification rules](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/non-iitg). The organizing committee’s decisions are final.

## 12. Common questions

**I've never done machine learning. Can I take part?**
Yes. The starter notebook gives you a working submission, and you can improve it one step at a time.

**Do I need an advanced model?**
Not to begin with. Understanding the data matters more here than using a complicated model.

**Something in the data looks odd. Is it a mistake?**
Investigate it. Working out what it means and what to do about it is part of the challenge.

**What is a "feature"?**
A piece of information you give your model. It can be a column you already have or something new you calculate from the columns.

**Where do I ask questions?**
Use the [participant community](https://ai-confluence-2026-hackathon.beamingflea16.chatgpt.site/community) for general questions. For account or upload issues, email event.aich@gmail.com with your team ID and submission ID if available.

---

**Good luck, and happy exploring!**
