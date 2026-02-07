cat > docs/quick-wins.md << 'EOF'
## Quick Wins (Copy-Paste Ready)

Get value in minutes with these one-line goals:

### 📧 Monitor Email for Urgent Messages
```
Goal: "Check my inbox every 10 minutes, flag emails from VIPs as urgent, send me a Slack notification"
```
**Generated**: Email monitor node → VIP detector → Slack notification node

---

### 🌐 Website Change Detector
```
Goal: "Check competitor.com/pricing every hour, email me if prices change by >10%"
```
**Generated**: Web scraper → Price parser → Change detector → Email sender

---

### 📊 Daily Sales Report
```
Goal: "Query our sales database at 9am daily, generate summary report, post to #sales-team Slack"
```
**Generated**: Database query node → Report generator → Slack poster → Scheduler

---

### 🔍 GitHub PR Reviewer
```
Goal: "Monitor our repo for new PRs, scan for security issues, auto-comment on findings, escalate critical issues to humans"
```
**Generated**: GitHub monitor → Security scanner → Auto-commenter → HITL node

---

### 🎫 Support Ticket Classifier
```
Goal: "Watch Zendesk, categorize tickets by urgency, auto-respond to FAQs, route complex ones to appropriate team"
```
**Generated**: Zendesk monitor → Classifier → FAQ matcher → Router → Team notifier

---

**All of these are single-goal inputs that generate fully working, production-ready agents.**

No boilerplate. No workflow coding. Just outcomes.
EOF
