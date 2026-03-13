# IEEE VIS 2020 Tweets — MongoDB Queries

Querying a MongoDB database of tweets from the 2020 IEEE VIS Conference using Node.js.

## Setup

Make sure you have Node.js and MongoDB Community Edition installed.

### Loading the data

1. Download the tweets dump: https://johnguerra.co/viz/influentials/ieeevis2020/ieeevis2020Tweets.dump.bz2
2. Extract the `.bz2` file to get `ieeevis2020Tweets.dump`
3. Start MongoDB:
   ```
   brew services start mongodb-community
   ```
4. Import into Mongo:
   ```
   mongoimport -h localhost:27017 -d ieeevisTweets -c tweet --file ieeevis2020Tweets.dump
   ```
   Should import 3,325 documents.

### Install dependencies

```
npm install
```

### Run queries

```
node Query1.js
node Query2.js
node Query3.js
node Query4.js
node Query5.js
```

## Results

**Query 1** — How many tweets are not retweets or replies?

Filters out tweets where `retweeted_status` exists and where `in_reply_to_status_id` is not null.

Result: **1,117 tweets**

---

**Query 2** — Top 10 screen names by follower count

Uses aggregation to group by screen name, grab the max follower count per user, and sort.

| # | Screen Name | Followers |
|---|-------------|-----------|
| 1 | @MSFTResearch | 513,811 |
| 2 | @darenw | 80,358 |
| 3 | @ComputerSociety | 57,455 |
| 4 | @AlbertoCairo | 57,407 |
| 5 | @visualisingdata | 50,158 |
| 6 | @RealGeneKim | 49,293 |
| 7 | @dataandme | 45,659 |
| 8 | @siggraph | 38,562 |
| 9 | @huggingface | 31,273 |
| 10 | @WorldProfessor | 29,717 |

---

**Query 3** — Who tweeted the most?

Groups by screen name and counts tweets per user.

Result: **@tmrhyne** with 156 tweets.

---

**Query 4** — Top 10 by average retweets (more than 3 tweets)

Groups by user, calculates tweet count and average retweet count, then filters to only users who tweeted more than 3 times.

| # | Screen Name | Avg Retweets | Tweets |
|---|-------------|-------------|--------|
| 1 | @DamonCrockett | 16.80 | 5 |
| 2 | @antarcticdesign | 14.00 | 4 |
| 3 | @mjskay | 13.83 | 6 |
| 4 | @AlbertoCairo | 13.71 | 7 |
| 5 | @chadstolper | 13.50 | 4 |
| 6 | @miskaknapek | 12.86 | 7 |
| 7 | @SlaveSocieties | 12.57 | 7 |
| 8 | @domoritz | 12.50 | 4 |
| 9 | @flekschas | 12.29 | 7 |
| 10 | @KadekASatriadi | 12.00 | 4 |

---

**Query 5** — Separate users into their own collection

This script creates two new collections:

- **users** — 1,135 unique user documents, pulled by grouping on `user.id` and taking the first user object for each.
- **Tweets_Only** — All 3,325 tweets but with the embedded `user` object removed. Instead, each tweet has a `user_id` field that references the user in the `users` collection.
