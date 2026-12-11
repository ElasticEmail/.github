<div align="center">

<a href="https://elasticemail.com"><img src="https://raw.githubusercontent.com/ElasticEmail/.github/main/profile/hero.jpg" alt="Elastic Email: Email API, SMTP, marketing tools and a shared inbox for teams" width="100%" /></a>

### Send email from your code with the Email API, and answer it as a team with Inbox.

[![Email API](https://img.shields.io/badge/Email%20API-v4-0A7BBB)](https://elasticemail.com/developers/api-documentation/rest-api)
[![Inbox API](https://img.shields.io/badge/Inbox%20API-v1-38B673)](https://api.inbox.elasticemail.com/v1/openapi.json)
[![SDKs](https://img.shields.io/badge/SDKs-12%20languages-0A7BBB)](#sdks)
[![MCP](https://img.shields.io/badge/MCP-compatible-5A45FF)](#ai-agents)
[![Examples](https://img.shields.io/github/stars/ElasticEmail/elasticemail-examples?logo=github&label=examples)](https://github.com/ElasticEmail/elasticemail-examples)
[![X (Twitter)](https://img.shields.io/badge/follow-%40Elastic__Email-000000?logo=x)](https://x.com/Elastic_Email)

[Email API](#email-api) •
[Inbox](#inbox) •
[SDKs](#sdks) •
[AI agents](#ai-agents) •
[Tools](#tools-and-integrations) •
[Blog](#from-the-blog) •
[Support](#support)

</div>

---

## What we build

**[Email API](#email-api)** sends email for your app: password resets, receipts, notifications and marketing campaigns, over a REST API or SMTP, with delivery statistics and events for every message.

**[Inbox](#inbox)** is a shared inbox for teams. Email to support@ or sales@ arrives in one place together with live chat and SMS, and the team assigns, answers and closes each conversation. Its API lets your own code do the same work.

Both come with official SDKs in the same 12 languages, runnable examples and an MCP server for AI assistants.

## Email API

<p align="center">
  <img src="https://raw.githubusercontent.com/ElasticEmail/.github/main/profile/email-api-quickstart.gif" alt="Sending a transactional email and loading delivery statistics with the Elastic Email Python SDK" width="820" />
</p>

Pick one, clone it, run it. Each starter sends a real email on the first run and is a complete app you can build on.

| Starter | What you get | Stack |
|---|---|---|
| [**Next.js app**](https://github.com/ElasticEmail/elasticemail-examples/tree/main/nextjs-elasticemail-examples) | API routes for sending, batch sends, attachments, templates, webhooks, inbound email and double opt-in, with a page per feature | TypeScript, Next.js 15 |
| [**Python web app**](https://github.com/ElasticEmail/elasticemail-examples/tree/main/python-elasticemail-examples) | The same `/send` API in Flask, FastAPI and Django, plus a single-file script for every feature | Python 3 |
| [**AI agent that sends email**](https://github.com/ElasticEmail/elasticemail-examples/tree/main/ai-agents-elasticemail-examples) | A Claude agent with a `send_email` tool and a recipient allowlist, so it can only send where you let it | TypeScript, Vercel AI SDK |

Before you run one: [create an account](https://elasticemail.com/account/), [verify your sending domain](https://help.elasticemail.com/en/articles/4934400-how-to-verify-your-domain) (Elastic Email only sends from verified domains) and create an API key under **Settings → Manage API Keys**.

```bash
git clone https://github.com/ElasticEmail/elasticemail-examples.git
cd elasticemail-examples
```

<table>
<tr><th>Next.js</th><th>Python</th><th>AI agent</th></tr>
<tr valign="top">
<td>

```bash
cd nextjs-elasticemail-examples/typescript
npm install
cp .env.example .env
npm run dev
```

</td>
<td>

```bash
cd python-elasticemail-examples
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python examples/fastapi_app.py
```

</td>
<td>

```bash
cd ai-agents-elasticemail-examples/vercel-ai-sdk
npm install
cp .env.example .env
npm start
```

</td>
</tr>
</table>

Put your API key and a sender on your verified domain in `.env`. Each starter's `QUICKSTART.md` covers the rest. Express, Laravel, Go, Rust, .NET, SvelteKit, serverless and 20+ other stacks are in [elasticemail-examples](https://github.com/ElasticEmail/elasticemail-examples).

<details>
<summary><b>No project yet? Send with curl</b></summary>

```bash
curl -X POST https://api.elasticemail.com/v4/emails/transactional \
  -H "X-ElasticEmail-ApiKey: $ELASTICEMAIL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "Recipients": { "To": ["recipient@example.com"] },
    "Content": {
      "From": "you@your-domain.com",
      "Subject": "Hello from Elastic Email",
      "Body": [{ "ContentType": "HTML", "Content": "<p>It works!</p>" }]
    }
  }'
```

</details>

## Inbox

<p align="center">
  <img src="https://raw.githubusercontent.com/ElasticEmail/.github/main/profile/inbox-quickstart.gif" alt="Listing open conversations and sending an email with the Elastic Email Inbox Python SDK" width="820" />
</p>

[elasticemail-inbox-examples](https://github.com/ElasticEmail/elasticemail-inbox-examples) has 12 examples in each of the 12 SDK languages: list open conversations, reply and add a note, send email, assign and close conversations in bulk, search, receive signed webhooks and follow the event feed.

You need an Inbox API key, which an Inbox admin creates in [Settings → API keys](https://inbox.elasticemail.com/dashboard/settings/apikeys).

```bash
git clone https://github.com/ElasticEmail/elasticemail-inbox-examples.git
cd elasticemail-inbox-examples/python
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt

export INBOX_API_KEY=cdk_live_...
python3 listInboxes.py
```

## SDKs

Each SDK is generated from its API's OpenAPI document, so every endpoint and model is available in every language. Install commands and examples are in each repository.

| Language | Email API ([REST v4](https://elasticemail.com/developers/api-documentation/rest-api)) | Inbox ([API v1](https://api.inbox.elasticemail.com/v1/openapi.json)) |
|---|---|---|
| **C# / .NET** | [elasticemail-csharp](https://github.com/ElasticEmail/elasticemail-csharp) [![NuGet](https://img.shields.io/nuget/v/ElasticEmail?logo=nuget&label=&color=004880)](https://www.nuget.org/packages/ElasticEmail) | [elasticemail-inbox-csharp](https://github.com/ElasticEmail/elasticemail-inbox-csharp) [![NuGet](https://img.shields.io/nuget/v/ElasticEmail.Inbox?logo=nuget&label=&color=004880)](https://www.nuget.org/packages/ElasticEmail.Inbox) |
| **PHP** | [elasticemail-php](https://github.com/ElasticEmail/elasticemail-php) [![Packagist](https://img.shields.io/packagist/v/elasticemail/elasticemail-php?logo=packagist&logoColor=white&label=&color=F28D1A)](https://packagist.org/packages/elasticemail/elasticemail-php) | [elasticemail-inbox-php](https://github.com/ElasticEmail/elasticemail-inbox-php) [![Packagist](https://img.shields.io/packagist/v/elasticemail/elasticemail-inbox-php?logo=packagist&logoColor=white&label=&color=F28D1A)](https://packagist.org/packages/elasticemail/elasticemail-inbox-php) |
| **Python** | [elasticemail-python](https://github.com/ElasticEmail/elasticemail-python) [![PyPI](https://img.shields.io/pypi/v/ElasticEmail?logo=pypi&logoColor=white&label=&color=3775A9)](https://pypi.org/project/ElasticEmail/) | [elasticemail-inbox-python](https://github.com/ElasticEmail/elasticemail-inbox-python) [![PyPI](https://img.shields.io/pypi/v/ElasticEmailInbox?logo=pypi&logoColor=white&label=&color=3775A9)](https://pypi.org/project/ElasticEmailInbox/) |
| **JavaScript / Node.js** | [elasticemail-js](https://github.com/ElasticEmail/elasticemail-js) [![npm](https://img.shields.io/npm/v/@elasticemail/elasticemail-client?logo=npm&label=&color=CB3837)](https://www.npmjs.com/package/@elasticemail/elasticemail-client) | [elasticemail-inbox-js](https://github.com/ElasticEmail/elasticemail-inbox-js) [![npm](https://img.shields.io/npm/v/@elasticemail/elasticemail-inbox-client?logo=npm&label=&color=CB3837)](https://www.npmjs.com/package/@elasticemail/elasticemail-inbox-client) |
| **TypeScript (axios)** | [elasticemail-ts-axios](https://github.com/ElasticEmail/elasticemail-ts-axios) [![npm](https://img.shields.io/npm/v/@elasticemail/elasticemail-client-ts-axios?logo=npm&label=&color=CB3837)](https://www.npmjs.com/package/@elasticemail/elasticemail-client-ts-axios) | [elasticemail-inbox-ts-axios](https://github.com/ElasticEmail/elasticemail-inbox-ts-axios) [![npm](https://img.shields.io/npm/v/@elasticemail/elasticemail-inbox-client-ts-axios?logo=npm&label=&color=CB3837)](https://www.npmjs.com/package/@elasticemail/elasticemail-inbox-client-ts-axios) |
| **Angular** | [elasticemail-ts-angular](https://github.com/ElasticEmail/elasticemail-ts-angular) [![npm](https://img.shields.io/npm/v/@elasticemail/elasticemail-client-ts-angular?logo=npm&label=&color=CB3837)](https://www.npmjs.com/package/@elasticemail/elasticemail-client-ts-angular) | [elasticemail-inbox-ts-angular](https://github.com/ElasticEmail/elasticemail-inbox-ts-angular) [![npm](https://img.shields.io/npm/v/@elasticemail/elasticemail-inbox-client-ts-angular?logo=npm&label=&color=CB3837)](https://www.npmjs.com/package/@elasticemail/elasticemail-inbox-client-ts-angular) |
| **Java** | [elasticemail-java](https://github.com/ElasticEmail/elasticemail-java) [![Maven](https://img.shields.io/maven-central/v/com.elasticemail/elasticemail?logo=apachemaven&label=&color=C71A36)](https://central.sonatype.com/artifact/com.elasticemail/elasticemail) | [elasticemail-inbox-java](https://github.com/ElasticEmail/elasticemail-inbox-java) [![Release](https://img.shields.io/github/v/release/ElasticEmail/elasticemail-inbox-java?logo=github&label=)](https://github.com/ElasticEmail/elasticemail-inbox-java/releases) |
| **Go** | [elasticemail-go](https://github.com/ElasticEmail/elasticemail-go) [![Release](https://img.shields.io/github/v/release/ElasticEmail/elasticemail-go?logo=github&label=)](https://github.com/ElasticEmail/elasticemail-go/releases) | [elasticemail-inbox-go](https://github.com/ElasticEmail/elasticemail-inbox-go) [![Release](https://img.shields.io/github/v/release/ElasticEmail/elasticemail-inbox-go?logo=github&label=)](https://github.com/ElasticEmail/elasticemail-inbox-go/releases) |
| **Ruby** | [elasticemail-ruby](https://github.com/ElasticEmail/elasticemail-ruby) [![RubyGems](https://img.shields.io/gem/v/ElasticEmail?logo=rubygems&logoColor=white&label=&color=E9573F)](https://rubygems.org/gems/ElasticEmail) | [elasticemail-inbox-ruby](https://github.com/ElasticEmail/elasticemail-inbox-ruby) [![RubyGems](https://img.shields.io/gem/v/ElasticEmailInbox?logo=rubygems&logoColor=white&label=&color=E9573F)](https://rubygems.org/gems/ElasticEmailInbox) |
| **Rust** | [elasticemail-rust](https://github.com/ElasticEmail/elasticemail-rust) [![crates.io](https://img.shields.io/crates/v/ElasticEmail?logo=rust&label=&color=DEA584)](https://crates.io/crates/ElasticEmail) | [elasticemail-inbox-rust](https://github.com/ElasticEmail/elasticemail-inbox-rust) [![crates.io](https://img.shields.io/crates/v/ElasticEmailInbox?logo=rust&label=&color=DEA584)](https://crates.io/crates/ElasticEmailInbox) |
| **Perl** | [elasticemail-perl](https://github.com/ElasticEmail/elasticemail-perl) [![Release](https://img.shields.io/github/v/release/ElasticEmail/elasticemail-perl?logo=github&label=)](https://github.com/ElasticEmail/elasticemail-perl/releases) | [elasticemail-inbox-perl](https://github.com/ElasticEmail/elasticemail-inbox-perl) [![Release](https://img.shields.io/github/v/release/ElasticEmail/elasticemail-inbox-perl?logo=github&label=)](https://github.com/ElasticEmail/elasticemail-inbox-perl/releases) |
| **Bash** | [elasticemail-bash](https://github.com/ElasticEmail/elasticemail-bash) [![Release](https://img.shields.io/github/v/release/ElasticEmail/elasticemail-bash?logo=github&label=)](https://github.com/ElasticEmail/elasticemail-bash/releases) | [elasticemail-inbox-bash](https://github.com/ElasticEmail/elasticemail-inbox-bash) [![Release](https://img.shields.io/github/v/release/ElasticEmail/elasticemail-inbox-bash?logo=github&label=)](https://github.com/ElasticEmail/elasticemail-inbox-bash/releases) |

## AI agents

| Project | What it does |
|---|---|
| [**elasticemail-mcp-server**](https://github.com/ElasticEmail/elasticemail-mcp-server) | MCP server for the Email API: lets Claude, Cursor, VS Code and other assistants send email and manage contacts, lists, campaigns and templates. Hosted at `https://mcp.elasticemail.com`, or run it yourself. |
| [**elasticemail-inbox-mcp**](https://github.com/ElasticEmail/elasticemail-inbox-mcp) | Hosted MCP server for Inbox: assistants read, answer and organize your team's shared inbox. Nothing to install: connect to `api.inbox.elasticemail.com/mcp`. |
| [**elasticemail-skills**](https://github.com/ElasticEmail/elasticemail-skills) | Agent skills that teach coding assistants the Email API. `npx skills add ElasticEmail/elasticemail-skills` |

## Tools and integrations

| Project | What it does |
|---|---|
| [**elasticemail-cli**](https://github.com/ElasticEmail/elasticemail-cli) | Command-line tool for sending email and campaigns and managing templates, contacts and domains. `npm install -g elastic-email-cli` |
| [**elasticemail-send-email-action**](https://github.com/ElasticEmail/elasticemail-send-email-action) | GitHub Action that sends email from a workflow, for example build reports or release notes. `uses: ElasticEmail/elasticemail-send-email-action@v1` |
| [**elasticemail-mautic-mailer**](https://github.com/ElasticEmail/elasticemail-mautic-mailer) | Mautic plugin for sending campaigns, segment emails and transactional mail through Elastic Email. |

## From the blog

- [Meet the Elastic Email CLI](https://elasticemail.com/blog/meet-the-elastic-email-cli): send email and campaigns and manage templates from your terminal, or script it with `--json`.
- [DMARC explained, with a guide to DMARCRadar](https://elasticemail.com/blog/dmarcradar-by-elastic-email-dmarc-explained-guide-to-the-new-monitoring-tool): what DMARC reports tell you and how to act on them.

More on the [Elastic Email blog](https://elasticemail.com/blog).

## Support

> [!IMPORTANT]
> The fastest way to get help is the **chat widget**: on [elasticemail.com](https://elasticemail.com) for the Email API, or in [Elastic Email Inbox](https://inbox.elasticemail.com) for Inbox. Our support team can help with your account, sending, deliverability and API questions.

- 💬 Chat with support on [elasticemail.com](https://elasticemail.com) or in [Inbox](https://inbox.elasticemail.com) (preferred)
- 📚 [Email API documentation](https://elasticemail.com/developers/api-documentation/rest-api) and the [Inbox OpenAPI document](https://api.inbox.elasticemail.com/v1/openapi.json)
- 🐛 GitHub issues in the relevant repository, for bugs in that SDK or tool only
- ✉️ [support@elasticemail.com](mailto:support@elasticemail.com)

## Contributing

Pull requests are welcome in every public repository. Please read our [contributing guide](https://github.com/ElasticEmail/.github/blob/main/CONTRIBUTING.md) (or the repository's own `CONTRIBUTING.md`) and follow our [Code of Conduct](https://github.com/ElasticEmail/.github/blob/main/CODE_OF_CONDUCT.md). To report a security vulnerability, follow our [security policy](https://github.com/ElasticEmail/.github/blob/main/SECURITY.md) and don't open a public issue.

> [!NOTE]
> The `ElasticEmail.WebApiClient-*` repositories contain the legacy **API v2** clients. They are archived and no longer maintained. New projects should use the v4 SDKs above.

<div align="center">
<sub>Made with ❤️ by the Elastic Email team</sub>
</div>
