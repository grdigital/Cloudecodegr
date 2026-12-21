# Cloudecodegr

Configuração do Claude Code com as **10 equipes / 60 especialistas** (skills, subagentes e MCPs).
Tudo é do projeto: abrir uma sessão do Claude Code nesta pasta já carrega tudo.

- `.claude/skills/` – skills instaladas (`skills-lock.json` registra a origem; atualizar com `npx skills update -p -y`)
- `.claude/agents/` – subagentes (The Agency, 100+ VoltAgent, AI Marketing)
- `.mcp.json` – servidores MCP que não precisam de chave (os de login OAuth pedem autorização em `/mcp`)

## Equipes

| Equipe | Item | Origem | Como ficou |
|---|---|---|---|
| 1 Design | UI UX Pro Max | nextlevelbuilder/ui-ux-pro-max-skill | skill |
| | Taste | leonxlnx/taste-skill | skill |
| | Impeccable | pbakaus/impeccable | skill |
| | Archify | tt-a1i/archify | skill |
| | Understand Anything | lum1104/Understand-Anything | skills |
| | Diagram Design | cathrynlavery/diagram-design | skill |
| 2 Pesquisa | Agent Reach | Panniantong/Agent-Reach | skill |
| | Last 30 Days | mvanhorn/last30days-skill | skill |
| | Graphify | safishamsi/graphify | skill |
| | Firecrawl | firecrawl/firecrawl-mcp-server | já conectado como conector do Claude |
| | Exa | exa-labs/exa-mcp-server | MCP `exa` |
| | Context7 | upstash/context7 | MCP `context7` + skills |
| 3 Escritório | Superpowers | obra/superpowers | skills |
| | Ponytail | DietrichGebert/ponytail | skills |
| | Skills by Anthropic | anthropics/skills | skills |
| | Caveman | JuliusBrussee/caveman | skills |
| | Claude-Mem | thedotmack/claude-mem | skills (memória completa exige o plugin) |
| | Google Workspace | taylorwilsdon/google_workspace_mcp | Gmail, Agenda e Drive já conectados como conectores |
| 4 SEO | Claude SEO | AgriciDaniel/claude-seo | skills |
| | Claude Blog | AgriciDaniel/claude-blog | skills |
| | GEO-SEO | zubair-trabzada/geo-seo-claude | skills |
| | Open SEO | Ryze-AI-Adgent/open-seo-mcp-claude-skills | skills |
| | Search Console MCP | AminForou/mcp-gsc | precisa de credencial Google (ver abaixo) |
| | DataForSEO | dataforseo/mcp-server-typescript | skill; MCP precisa de login (ver abaixo) |
| 5 Marketing | Marketing Skills | coreyhaines31/marketingskills | skills |
| | Humanizer | blader/humanizer | skill |
| | AI Marketing | zubair-trabzada/ai-marketing-claude | skills `market-*` + 5 subagentes |
| | AI Marketing Skills | ericosiu/ai-marketing-skills | skills |
| | Resend | resend/mcp-send-email | precisa de chave (ver abaixo) |
| | PostHog | PostHog/mcp | MCP `posthog` (login) |
| 6 Anúncios | Claude Ads | AgriciDaniel/claude-ads | skills |
| | Meta Ads MCP | pipeboard-co/meta-ads-mcp | MCP `meta-ads` (login) |
| | Google Ads MCP | googleads/google-ads-mcp | precisa de credencial (ou use o conector Windsor.ai) |
| | Facebook Ads MCP | gomarble-ai/facebook-ads-mcp-server | precisa de token (ou use o conector Windsor.ai) |
| | Ads Audit | tapanshah/ads-audit-claude | skills |
| | Google Analytics MCP | googleanalytics/google-analytics-mcp | precisa de credencial (ou use o conector Windsor.ai) |
| 7 Redes sociais | Social Media Skills | charlie947/social-media-skills | skills |
| | HyperFrames | heygen-com/hyperframes | skills |
| | Remotion | remotion-dev/remotion | skills |
| | Postiz | gitroomhq/postiz-agent | skill (o repositório do print não tem skill) |
| | Viral Content | vyralcontent/content-skills | skills |
| | ElevenLabs | elevenlabs/elevenlabs-mcp | precisa de chave (ver abaixo) |
| 8 Automação | n8n MCP | czlonkowski/n8n-mcp | MCP `n8n-mcp` |
| | n8n Skills | czlonkowski/n8n-skills | skills |
| | Composio | ComposioHQ/composio | skills |
| | Browser Use | browser-use/browser-use | skills |
| | Activepieces | activepieces/activepieces | precisa de conta/URL própria |
| | Playwright MCP | microsoft/playwright-mcp | MCP `playwright` |
| 9 Crescimento | Knowledge Work | anthropics/knowledge-work-plugins | skills |
| | Stripe | stripe/agent-toolkit | MCP `stripe` (login) + skills |
| | Hormozi Audit | viclaranja/hormozi-ai-skill | skills |
| | Wondel Skills | wondelai/skills | skills |
| | Twenty CRM | twentyhq/twenty | precisa de instância própria |
| | Shopify | Shopify/dev-mcp | removido a pedido |
| 10 Experts | LLM Council | karpathy/llm-council | é um app web, não skill; use a Council Skill |
| | Council Skill | aiwithremy/claude-skills-llm-council | skill |
| | Hormozi Skills | alexsmedile/hormozi-skills | skills |
| | Cold Outreach | rediumvex/hormozi-sales-cold-outreach-claude | skills |
| | The Agency | msitarzewski/agency-agents | subagentes |
| | 100+ Subagents | VoltAgent/awesome-claude-code-subagents | subagentes |

## MCPs que precisam de chave

Rode no seu computador com a chave (nunca grave a chave neste repositório):

```bash
claude mcp add resend -e RESEND_API_KEY=... -- npx -y resend-mcp
claude mcp add elevenlabs -e ELEVENLABS_API_KEY=... -- uvx elevenlabs-mcp
claude mcp add dataforseo -e DATAFORSEO_USERNAME=... -e DATAFORSEO_PASSWORD=... -- npx -y dataforseo-mcp-server
```

Search Console, Google Ads, Google Analytics, Facebook Ads, Activepieces e Twenty seguem o README de cada repositório (credenciais Google/Meta ou instância própria).
