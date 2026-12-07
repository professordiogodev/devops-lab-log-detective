<p align="center"><img src="assets/banner.svg" alt="Shell: The 03:12 Incident" width="100%"></p>

| | |
|-|-|
| **Time** | 75-90 min |
| **Cost** | free |
| **You need** | Bash, Python 3 and the usual Linux tools (awk, sort, uniq, grep, cut) |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** something went wrong on the website overnight, and the only evidence is a 40,000-line log file. You learn to question it with classic command-line tools, then complete two small scripts: one that summarises any log, and one that raises an alert.

| You start with | You finish with |
|----------------|-----------------|
| one big access log and four unanswered questions | the four answers backed by evidence, `analyze.sh` and `alert.sh` that work on any log, and a green `verify.sh` |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=69de5507" width="300" alt="Log lines being counted and grouped into a summary"></p>

At 03:12 the site started failing, and at 03:19 it recovered by itself. Security noticed odd traffic, and finance asks why the bandwidth bill grew. The CEO wants one page by 10:00, and nobody can read 40,000 lines by eye.

> [!IMPORTANT]
> **Your mission**
> - Explore the log with the classic text tools (`grep`, `awk`, `cut`, `sort`, `uniq`)
> - Reconstruct the night: outage, scraper, password guesser, slow period
> - Complete `analyze.sh` and `alert.sh` so anyone on the team can run them
> - Explain the incident in a short, evidence-based timeline

**Time:** 75-90 min | **Cost:** free | **You need:** Bash, Python 3, `awk`, `sort`, `uniq` in your Ubuntu environment

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

Fork this repository, clone your fork, and run:

```bash
./setup.sh
```

Run it **without** `sudo`.

You get `data/access.log`. Every line looks like this:

```text
192.0.2.42 - - [10/Nov/2026:00:00:03 +0000] "GET /healthz HTTP/1.1" 200 60 "-" "kube-probe/1.30" 0.005
```

In order: client IP, two unused fields, time, request (method, path, protocol), status, bytes, referrer, user agent, and the **request time in seconds**.

**Words you will meet in this lab:**

| Word | Meaning |
|------|---------|
| **status code** | the three-digit answer of the server: `2xx` worked, `3xx` redirect, `4xx` the client asked wrongly, `5xx` the **server** failed |
| `401` / `404` | "you are not logged in" / "that page does not exist" |
| **user agent** | the name the program making the request gives itself (`Mozilla/5.0` for a browser, `python-requests` for a script) |
| **scraper / bot** | a program that requests pages automatically, much faster and more regularly than a person |
| **field** (in `awk`) | a "word" of the line: `awk '{print $9}'` prints the 9th word of every line, `$NF` is the last one |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Your toolbox: seven small tools in ten minutes

You have not used these tools before, and that is fine: each does one tiny job, and the trick of the lab is **chaining** them with the pipe `|` (it feeds the output of one tool into the next). Learn them on a six-line toy log first, then use them on the real one.

```bash
mkdir -p ~/tools-demo && cd ~/tools-demo
cat > mini.log <<'EOF'
10.0.0.1 GET /home 200
10.0.0.2 GET /shop 200
10.0.0.1 GET /shop 404
10.0.0.3 POST /login 401
10.0.0.1 GET /home 200
10.0.0.2 GET /home 500
EOF
```

Each line is: who (IP), what they did, the path, and the status code. Run each command below and compare with **You should see**.

### Look at a file: `wc`, `head`, `tail`

```bash
wc -l mini.log        # how many lines
head -2 mini.log      # the first 2 lines
tail -1 mini.log      # the last line
```

**You should see** `6 mini.log`, then the first two lines, then `10.0.0.2 GET /home 500`.

### Keep only some lines: `grep`

`grep TEXT file` prints the lines that contain TEXT.

```bash
grep 404 mini.log     # lines containing 404
grep -c GET mini.log  # -c: just count them
grep -v 200 mini.log  # -v: the lines that do NOT contain 200
```

**You should see** one line with `/shop 404`, then `5`, then the three lines that are not `200`.

### Keep only some columns: `cut` and `awk`

Both split a line into **fields** (the "words"). `cut` needs to be told the separator (`-d' '` is a space) and the field number (`-f1`):

```bash
cut -d' ' -f1 mini.log        # the first field of every line
```

`awk` splits on spaces by itself and calls the fields `$1`, `$2`, `$3`... (`$NF` is the last one). It is more powerful: it can print any fields, and also **choose lines by a test**.

```bash
awk '{print $3}' mini.log                  # the third field: the path
awk '$4 == 200' mini.log                   # only the lines whose 4th field is 200
awk '$4 >= 400 {print $1, $4}' mini.log    # for lines with status 400 or more: print the IP and the status
awk '$4 >= 400 {n++} END {print n}' mini.log   # count those lines (n++ adds one; END runs once, at the end)
```

**You should see** the six IPs; then the paths; then three lines with `200`; then `10.0.0.1 404`, `10.0.0.3 401`, `10.0.0.2 500`; then `3`. Read the pattern: **`awk 'TEST {ACTION}'`** means "for each line where TEST is true, do ACTION". With no test it runs on every line, with no action it prints the line.

### Count things: `sort` and `uniq -c`

`uniq -c` counts **repeated neighbouring lines**, so the lines must be sorted first. See what happens without the `sort`:

```bash
cut -d' ' -f1 mini.log | uniq -c            # WRONG: nothing is next to its twin
cut -d' ' -f1 mini.log | sort | uniq -c     # right
```

**You should see** six lines each with a count of `1` the first time, and `3 10.0.0.1`, `2 10.0.0.2`, `1 10.0.0.3` the second time. Add a last `sort -rn` to put the biggest count first (`-r` reverse, `-n` as numbers) and `head -1` to keep only the top one:

```bash
cut -d' ' -f1 mini.log | sort | uniq -c | sort -rn | head -1
```

**You should see** `3 10.0.0.1`: the busiest client. This one line, **`sort | uniq -c | sort -rn | head`**, is the heart of log analysis. Read it aloud: "sort, count the repeats, biggest first, show the top".

### The remaining tricks

| Command | What it does |
|---------|--------------|
| `sort -u` | sort and keep one of each value (`... \| sort -u \| wc -l` counts the **different** values: here `3`) |
| `sed -n '1p;$p'` | print only the first and the last line |
| `awk '{print substr($1,14,5)}'` | cut 5 characters out of field 1, starting at character 14 (used later to get `03:12` out of a time) |

`man awk`, `man sort` and `man uniq` have the full story; for this lab, what you just saw is enough. If you can say what `sort | uniq -c | sort -rn | head` does to a list, you are ready for the real log.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon: learn the format with your own eyes

<p align="center"><img src="assets/gifs/recon.gif?v=6ea3cfc1" width="640" alt="Terminal recording: counting lines in the access log and counting HTTP status codes with awk, sort and uniq"></p>

Do these by hand in the terminal first. Do not write a script yet. Go back to the toolbox above whenever a command feels unfamiliar.

1. How many lines are there? (`wc -l`) What are the first and last timestamps? (`head -1`, `tail -1`)
2. `awk '{print $9}' data/access.log | sort | uniq -c | sort -rn`: what does each stage of the pipeline do? Run it one stage at a time (add one `|` stage per run, with `| head` at the end) and watch the output change. The last stage should look like a table: a count, then a status code, biggest count first.
3. How many requests failed with a 5xx status? Is that a lot? (Percentage, not count.)
4. Which `awk` field numbers hold the IP, the time, the method, the path and the status? Print each one for the first three lines (for example `head -3 data/access.log | awk '{print $1, $4}'`, then try other numbers).

<details>
<summary>Show the field numbers</summary>

IP `$1`, time `$4` (it starts with `[`), method `$6` (it starts with `"`), path `$7`, status `$9`, bytes `$10`, request time `$NF` (the last one). `head -3 data/access.log | awk '{print $1, $4, $6, $7, $9}'` prints all five.

</details>

> [!NOTE]
> **Predict** Out of all requests, what percentage are 5xx? Write a number, then compute it.

<details>
<summary>Show a way to compute it</summary>

`awk '$9 >= 500 {n++} END {printf "%.1f%%\n", 100 * n / NR}' data/access.log`: `n++` counts the matching lines, `NR` is the number of lines read, and `END` runs once at the end. For the log you generated the answer is about 2.3%.

</details>

> [!NOTE]
> **Think** Why does `sort | uniq -c | sort -rn` appear in nearly every log analysis? What breaks if you forget the first `sort`?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Investigate: the four stories

Use your pipelines to answer, and keep the commands. They go into your submission.

1. **The outage.** Which requests returned 5xx? Which path? Print only the time (hour and minute) of every 5xx and count them per minute. (The time is field `$4`, like `[10/Nov/2026:03:12:44`; `substr($4,14,5)` cuts out the `03:12` part.) When did it start, when did it end, and which minute was the worst?
2. **The scraper.** Which IP made by far the most requests? What is its user agent? What status codes does it get? Look at the paths it requests: are they paths real users would visit? How can you tell a bot from a busy customer?
3. **The password guesser.** Which requests return 401? To which path, from which IP, at what time of day? How many in how many minutes?
4. **The slow hour.** The last field is the request time. Which requests took more than 3 seconds? Which path, which time window? (Hint: `awk '$NF > 3'`.)

<details>
<summary>Stuck on a story? Show the pipeline shape</summary>

All four stories are the same recipe as Part 1: **pick a field, count the values, look at the top**.

- **Outage:** `awk '$9 >= 500 {print substr($4,14,5)}' data/access.log | sort | uniq -c`, and the same with `$7` (the path) instead of the time.
- **Scraper:** `awk '{print $1}' data/access.log | sort | uniq -c | sort -rn | head`, then `grep THE_IP data/access.log | head` to read what that IP asks for, and its user agent.
- **Password guesser:** `awk '$9 == 401 {print $1, $7}' data/access.log | sort | uniq -c | sort -rn | head`; for the time window, print `substr($4,14,5)` and look at the first and last values (`sort | sed -n '1p;$p'`).
- **Slow hour:** `awk '$NF > 3 {print $7, substr($4,14,5)}' data/access.log | sort | uniq -c | sort -rn | head`.

</details>

> [!WARNING]
> **Break it** Your colleague says "the 5xx at 03:12 were a DDoS". Use the data to argue for or against: how many different client IPs hit the failing endpoint during the outage, compared with a normal hour? (`sort -u` keeps one of each value, and `wc -l` counts them.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Build analyze.sh

`analyze.sh` is already in the repository. Open it with `nano analyze.sh` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes) and read it: the checks and the first three sections (`TOTAL`, `STATUS`, `TOP_IPS`) are written for you as examples, with a comment that explains each one. **Your job is the two `TODO` sections at the end**: `TOP_5XX_PATHS` (the `TOP_IPS` pipeline with one change) and `PEAK_5XX_MINUTE` (the same idea, with the three changes listed in the file). Run `./analyze.sh data/access.log` after each one.

Two bits of notation in the file that the toolbox did not show:

- `awk '$9 ~ /^5/'` means "lines whose 9th field **starts with** 5" (`~` is "matches", `/^5/` is the pattern "starts with 5"), which catches 500, 502, 503 and so on in one test.
- `sort -k1,1nr -k2,2` means "sort by the count first (biggest first), and when counts tie, by the value A to Z". That is the tie rule of the output format below.

`analyze.sh <logfile>` prints **exactly** this format (the tests compare it line by line):

```text
TOTAL 47620
STATUS 2xx 18307
STATUS 3xx 23022
STATUS 4xx 5179
STATUS 5xx 1112
TOP_IPS
3500 198.51.100.77
600 203.0.113.9
259 10.20.1.98
253 10.20.5.26
249 10.20.5.248
TOP_5XX_PATHS
1112 /shorten
PEAK_5XX_MINUTE 03:15 187
```

(The numbers above are for the log you generated. Yours must work for any log.)

Rules:

- `TOP_IPS` and `TOP_5XX_PATHS` show up to five lines: count, then the value. Highest count first; on a tie, sort the value alphabetically.
- `PEAK_5XX_MINUTE` is the `HH:MM` with the most 5xx and its count. If there are no 5xx at all print `PEAK_5XX_MINUTE none 0`, and `TOP_5XX_PATHS` has no lines.
- Always print the four `STATUS` lines, even when a class has 0.
- No argument: print a usage message to stderr and exit **2**. File missing or unreadable: an error on stderr and exit **2**.

Compare your output with the block above, line by line. Tip: the two sections you write are the pipelines you already ran in Part 2.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Build alert.sh

`alert.sh` is in the repository too, almost finished: it already counts the requests, computes the percentage and compares it with the threshold. Open it with `nano alert.sh`: **your job is the `TODO` at the end**, the decision. `alert.sh <logfile> <threshold-percent>` must:

- If it is **greater than** the threshold: print `ALERT: ...` with the numbers and exit **1**.
- Otherwise print `OK: ...` and exit **0**.
- Wrong number of arguments: usage, exit **2** (done for you).

Try it: `./alert.sh data/access.log 1` must print `ALERT: ...`, and `./alert.sh data/access.log 5` must print `OK: ...`. Check the exit code with `echo $?`.

> [!NOTE]
> **Think** Why use the exit code instead of only printing text? Imagine the script running from cron every minute and from a CI pipeline step: what does each one do with a non-zero exit code? What threshold would you set for Clippy, and what would a threshold that is too low cost the team?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=0218040e" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 12 of 12"></p>

```bash
./verify.sh
```

It tests both scripts on your incident log **and on logs it generates just now with different data**, so hard-coded answers will fail.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=393740a0" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 1 of 1"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It deletes the generated `data/` folder.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `analyze.sh` and `alert.sh`: your two scripts, committed to the repo

**Questions to answer**

1. Tell the story of the night in 5-8 lines: when did the outage start and end, which endpoint failed, and what was the peak minute? Back every claim with the command that produced it.
2. Which IP is scraping Clippy and how do you know it is a bot and not a busy customer? Which IP is attacking the admin login and what evidence shows it?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
