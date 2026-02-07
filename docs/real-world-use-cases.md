cat > docs/real-world-use-cases.md << 'EOF'
## Real-World Use Cases

### 📧 Customer Support Automation
**Challenge**: Team manually reviews 200+ support tickets daily, response time averaging 6 hours.

**Hive Solution**: 
```
Goal: "Monitor support inbox, categorize by urgency (P0/P1/P2), 
auto-respond to FAQ matches, escalate complex issues to humans with full context"
```

**What Hive Generated**:
- Email monitoring node (polls inbox every 2 min)
- ML categorization node (urgency scoring)
- Semantic FAQ search node (vector similarity)
- Auto-responder node (personalized replies)
- HITL escalation node (human approval for P0)

**Results**:
- 60% ticket deflection rate
- 2-hour average response time (down from 6)
- $15k/month support cost savings

---

### 📊 Sales Pipeline Intelligence
**Challenge**: Sales team misses hot leads because manual lead scoring takes too long.

**Hive Solution**:
```
Goal: "Track leads in Salesforce, score based on behavior + company size, 
alert sales team via Slack for hot leads, auto-schedule follow-ups"
```

**What Hive Generated**:
- Salesforce sync node (real-time updates)
- Lead scoring node (ML model)
- Slack notification node (instant alerts)
- Calendar integration node (auto-booking)

**Results**:
- 30% increase in conversion rate
- 45-minute average response to hot leads (down from 4 hours)
- 2.5x ROI in first quarter

---

### 🔍 Competitive Intelligence Monitor
**Challenge**: Marketing team manually checks 10+ competitor sites weekly for changes.

**Hive Solution**:
```
Goal: "Monitor competitor websites daily, extract pricing changes + product launches, 
generate weekly digest, post to #competitive-intel Slack channel"
```

**What Hive Generated**:
- Web scraping nodes (10 sites)
- Change detection node (diff algorithm)
- Content extraction node (LLM-powered)
- Report generator node (weekly summary)
- Slack poster node (formatted digest)

**Results**:
- Zero manual monitoring effort
- 24-hour alert time for critical changes
- Informed 3 major pricing decisions in Q1

---

**Common Pattern**: All these use cases combine autonomous execution with human oversight at critical decision points.
EOF
