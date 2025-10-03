Achieve different **cron expressions per file** for time-sensitive missing file alerts in **Splunk Cloud**, **but not using native alert scheduling** alone.

---

### 🔥 Your Goal:

> Each file has its **own expected arrival schedule** (e.g., hourly, daily at specific time), and if it's missing based on **that schedule**, you want to **alert the right person** — all in Splunk **Cloud**.

---

## ✅ Solution: “Cron-Per-File” Behavior Using Lookup + SPL Logic

Since **Splunk only allows one cron schedule per saved search**, you **simulate per-file schedules** inside a **single scheduled search** by:

### ✅ 1. **Storing cron-like schedule info in a lookup**

Example: `file_schedule.csv`

```csv
file,email,schedule_type,schedule_value
/app1/file1.log,alice@example.com,daily,10:00
/app2/file2.log,bob@example.com,hourly,:15
/app3/file3.log,carol@example.com,weekly,Wed 09:30
```

| Column           | Meaning                                                                       |
| ---------------- | ----------------------------------------------------------------------------- |
| `schedule_type`  | `daily`, `hourly`, `weekly`, etc.                                             |
| `schedule_value` | Time part (e.g., `10:00` for daily, `:15` for hourly, `Wed 09:30` for weekly) |

---

### ✅ 2. **Scheduled SPL Search (e.g. every 5 or 10 minutes)**

You run one smart scheduled search, and inside that search, you **only check files whose schedule matches the current time**.

This mimics per-file cron behavior.

---

## 🔍 How SPL Looks (Example)

```spl
| inputlookup file_schedule.csv
| eval now=strftime(now(), "%a %H:%M")
| eval now_time=strftime(now(), "%H:%M")
| eval now_minute=strftime(now(), ":%M")

| eval should_check=case(
    schedule_type=="daily" AND schedule_value==now_time, 1,
    schedule_type=="hourly" AND schedule_value==now_minute, 1,
    schedule_type=="weekly" AND schedule_value==now, 1,
    true(), 0
)
| where should_check=1
```

This filters down only to files that are **scheduled to arrive right now**.

---

### 🔍 Add: Check for file arrival

```spl
| join type=left file
    [ search index=your_index earliest=-90m
      | stats latest(_time) as last_seen by file
      | eval received=1 ]
| where isnull(received)
```

---

### 📬 Then: Use `map` to send emails dynamically

```spl
| map maxsearches=50 search="
    | makeresults 
    | eval to=\"$email$\", 
           subject=\"Missing File Alert: $file$\", 
           message=\"Expected file $file$ was scheduled to arrive at $schedule_value$ ($schedule_type$), but was not found.\"
    | sendemail to=$to$ subject=$subject$ message=$message$"
```

---

## ✅ Recap:

| Capability                        | Achieved? | How                                |
| --------------------------------- | --------- | ---------------------------------- |
| Different cron schedule per file  | ✅ Yes     | Handled inside SPL                 |
| Time-aware missing file detection | ✅ Yes     | Based on current time and schedule |
| Targeted alerting                 | ✅ Yes     | Email pulled from lookup           |
| Works in Splunk Cloud             | ✅ Yes     | 100% SPL, no custom scripts        |


