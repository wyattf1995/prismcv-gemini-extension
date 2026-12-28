# PrismCV for Gemini CLI

Check a resume against a pasted job description, save improved resumes, and privately track job applications in [PrismCV](https://prismcv.com) from Gemini CLI.

> **Eligibility:** You must be **16 or older** to use PrismCV, even without an account.

## Install

```bash
gemini extensions install https://github.com/wyattf1995/prismcv-gemini-extension
```

Authenticate when using account tools (`save_resume`, `track_application`, `list_applications`, `update_application`):

```text
/mcp auth prismcv
```

## Included Tools

| Tool | Account required | What it does |
|---|---|---|
| `check_resume` | No | Checks resume text alone or against a pasted job description |
| `save_resume` | Yes | Saves a new resume copy to PrismCV Documents |
| `track_application` | Yes | Privately tracks a role you name as `prepared` or `applied` |
| `list_applications` | Yes | Lists tracked applications with timezone-aware dates |
| `update_application` | Yes | Updates status, appends a note, or sets a dated next step |

## Privacy & Support

- **Docs:** https://prismcv.com/assistants
- **Privacy:** https://prismcv.com/privacy
- **Terms:** https://prismcv.com/terms
- **Support:** hello@endpaperlabs.com
