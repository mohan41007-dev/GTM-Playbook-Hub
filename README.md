# 🌐 Enterprise GTM Playbook Engine & RSVP Booster

An autonomous Marketing Operations Multi-Agent task force built using the **Microsoft AutoGen (v0.4+)** orchestration framework and a thread-safe, high-contrast asynchronous **Streamlit** presentation layer. 

This repository houses the production-ready prototype designed to ingest unstructured enterprise technical data matrices (e.g., **FE fundinfo** OpenFunds schema updates) and automatically compile distribution-ready strategic launch playbooks and real-time marketing intervention plans.

---

## 🏗️ System Architecture & Framework Patterns
The engine leverages decentralized, specialized agents operating within a managed state container. 

To bypass standard thread-locking issues inherent to Streamlit's background execution workers (`ScriptRunner.scriptThread`), the asynchronous AutoGen lifecycle is completely isolated inside a custom runtime event loop handler:

```python
# Thread-safe execution isolation pattern utilized in the core engine
loop = asyncio.new_event_loop()
asyncio.set_event_loop(loop)
compiled_results = loop.run_until_complete(run_gtm_agent_factory(...))
loop.close()
