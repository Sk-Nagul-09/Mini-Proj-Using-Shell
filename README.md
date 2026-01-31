# 🚀 Disk Usage Monitoring using Shell Script + AWS SNS

[![Shell Script](https://img.shields.io/badge/Language-Bash-green)](https://www.gnu.org/software/bash/)  
[![AWS](https://img.shields.io/badge/Cloud-AWS-orange)](https://aws.amazon.com/)  
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)  

---

## 💡 Project Overview

This **mini DevOps project** monitors disk usage on an **AWS EC2 instance** and sends **real-time email alerts** when usage exceeds a set threshold.  

Perfect for preventing **disk-full errors**, which can cause downtime, data loss, or service issues.

---

## ✨ Features

- ✅ Monitors disk usage for all mounted volumes `/dev/*`  
- ✅ Sends email alerts via **AWS SNS** when threshold is exceeded  
- ✅ Configurable disk usage threshold (default 50%)  
- ✅ Lightweight & easy to integrate with **cron**  
- ✅ Real-world **DevOps automation practice**  

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| 📝 Bash / Shell | Scripting and automation |
| ☁️ AWS EC2 | Host the monitoring script |
| 🔔 AWS SNS | Sending email notifications |
| Linux commands | `df`, `df -h`, `./"filename"` |

---

## ⚙️ How it Works

1️⃣ Fetches disk usage using `df -h` 🖥️  
2️⃣ Compares usage with the defined threshold 📊  
3️⃣ Sends an alert email via **AWS SNS** if threshold is exceeded 📧  
4️⃣ Can be scheduled with **cron** for automatic monitoring ⏱️  

---

## 📝 Script Sample

```bash
#!/bin/bash

THRESHOLD=50
TOPIC_ARN="arn:aws:sns:ap-south-1:436471025554:Disk-Usage-Alert"
HOSTNAME=$(hostname)
DATE=$(date "+%Y-%m-%d %H:%M:%S")
SUBJECT="Disk usage Alert"
BODY=""
ALERT=false

while read -r filesystem size used avail percent mount; do
    USAGE=$(echo "$percent" | tr -d '%')

    if [ "$USAGE" -ge "$THRESHOLD" ]; then
        BODY+="Disk alert from $HOSTNAME at $DATE:\n"
        BODY+="$mount is at ${USAGE}% usage\n"
        ALERT=true
    fi
done < <(df -h | grep '^/dev')

if [ "$ALERT" = true ]; then
    aws sns publish \
        --region ap-south-1 \
        --topic-arn "$TOPIC_ARN" \
        --subject "$SUBJECT" \
        --message "$BODY"
fi
```
## ⚡ Testing the Script

1️⃣ Upload the script to your EC2 instance.

2️⃣ Make it executable:
```bash

chmod +x disk_alert.sh
```

3️⃣ Run the script manually:
```bash

./disk_alert.sh
```


4️⃣ Simulate threshold breach by creating a dummy file on root volume:
```bash

sudo dd if=/dev/zero of=/var/tmp/dummyfile bs=5M count=600
```

5️⃣ Check your email for the alert 📩

6️⃣ Remove the test file after testing:
```bash

sudo rm -f /var/tmp/dummyfile
```

## 📌 Optional Improvements

⏱️ Schedule the script via cron for automatic monitoring

✉️ Add alert suppression so email is sent only once per threshold breach

💬 Integrate Slack or Teams notifications for multi-channel alerts

📸 Screenshots

## 🖥️ Script running on EC2

![Script Running on EC2](screenshots/<img width="1920" height="1080" alt="Screenshot (183)" src="https://github.com/user-attachments/assets/38ad68ca-e2b6-4426-9093-7a64f4b2e110" />)


## 📧 Sample alert email received

![Sample Alert Email](screenshots/<img width="1920" height="1032" alt="Screenshot (180)" src="https://github.com/user-attachments/assets/a661cf70-9ab4-477d-ba06-c69509775d40" />
)

## 🔔 AWS SNS Topic configuration

![AWS SNS Topic Configuration](screenshots/<img width="1920" height="1024" alt="Screenshot (182)" src="https://github.com/user-attachments/assets/e2ac70df-e7f5-44be-9be6-7898b8ba0958" />
)


## 💡 Key Takeaways

📝 Learned Linux shell scripting for automation

☁️ Practiced AWS SNS integration for notifications

🚀 Implemented real-world DevOps monitoring workflow

⚡ Gained experience in alerting & proactive infrastructure management
