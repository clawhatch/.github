<p align="center">
  <img src="https://raw.githubusercontent.com/clawhatch/clawhatch/main/assets/logo.png" alt="Clawhatch" width="200" />
</p>

<h1 align="center">Clawhatch</h1>

<p align="center">
  <strong>Security scanner for AI agents.</strong><br/>
  128 checks. Under 1 second. 100% local.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/clawhatch"><img src="https://img.shields.io/npm/v/clawhatch?color=cc2936&label=npm" alt="npm version" /></a>
  <a href="https://github.com/clawhatch/clawhatch/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-cc2936" alt="MIT License" /></a>
  <a href="https://clawhatch.com"><img src="https://img.shields.io/badge/web-clawhatch.com-cc2936" alt="Website" /></a>
</p>

---

### What we do

We build security tooling for the AI agent ecosystem. Our scanner audits OpenClaw configurations for hardcoded credentials, missing sandboxes, exposed gateways, weak access controls, and 124 other security issues.

```bash
npx clawhatch scan
```

### Why it matters

We [audited public GitHub repos](https://clawhatch.com/blog/state-of-ai-agent-security-2026) and found that **100% of publicly committed AI agent configs had security issues** — hardcoded API keys, no sandboxing, exposed gateways, no access controls.

AI agents have shell access, file I/O, browser control, and messaging capabilities. A misconfigured agent is a compromised system.

### Links

| | |
|---|---|
| 🌐 **Website** | [clawhatch.com](https://clawhatch.com) |
| 📦 **Scanner** | [npm: clawhatch](https://www.npmjs.com/package/clawhatch) |
| 📊 **Security Report** | [State of AI Agent Security 2026](https://clawhatch.com/blog/state-of-ai-agent-security-2026) |
| 📖 **Docs** | [clawhatch.com/docs](https://clawhatch.com/docs) |
| 📧 **Contact** | [clawhatch@proton.me](mailto:clawhatch@proton.me) |

---

<p align="center">
  <sub>Built by security researchers. MIT licensed. Zero telemetry unless you opt in.</sub>
</p>
