cat > docs/comparison-table.md << 'EOF'
## Why Hive vs. Other Frameworks?

| Feature | LangChain | CrewAI | AutoGen | **Hive** |
|---------|-----------|---------|---------|----------|
| **Define workflows in code** | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No - use goals |
| **Auto-generate agent graphs** | ❌ | ❌ | ❌ | ✅ **Yes** |
| **Self-healing on failures** | ❌ | ❌ | Partial | ✅ **Yes** |
| **Built-in HITL nodes** | Manual | Manual | Manual | ✅ **Built-in** |
| **Production observability** | Manual setup | Manual setup | Manual setup | ✅ **Built-in** |
| **Cost budget controls** | Manual | Manual | Manual | ✅ **Built-in** |
| **Framework dependencies** | Heavy | Medium | Medium | ✅ **Zero** |
| **Learning curve** | High | Medium | High | ✅ **Low** |

### Key Differentiators

**Hive is the only framework where you describe *outcomes*, not *workflows*.**

- **LangChain**: Great for building chains, but you write all the orchestration code
- **CrewAI**: Good for role-based agents, but static workflows
- **AutoGen**: Powerful multi-agent, but complex setup and no self-improvement
- **Hive**: Goal → Auto-generated graph → Self-healing → Production-ready

### When to Use What

Use **LangChain** if: You need extensive integrations and don't mind coding workflows

Use **CrewAI** if: You want role-based collaboration with predefined patterns

Use **AutoGen** if: You need research-grade multi-agent conversations

Use **Hive** if: You want agents that **write themselves**, **heal themselves**, and **run in production**
EOF
