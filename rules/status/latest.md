# Optimized rule status

Generated: 2026-12-31T06:08:15.213Z

| Provider | Policy | Domain | IP CIDR | Residual | Process | Total |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| custom-direct | DIRECT | 15 | 0 | 1 | 6 | 22 |
| apple-ai | 其他 AI 服务 | 13 | 0 | 0 | 0 | 13 |
| openai | OpenAI | 29 | 0 | 0 | 0 | 29 |
| gemini | Gemini | 64 | 0 | 0 | 0 | 64 |
| claude | Claude | 21 | 0 | 0 | 0 | 21 |
| copilot | 其他 AI 服务 | 7 | 0 | 0 | 0 | 7 |
| tiktok | TikTok | 44 | 0 | 0 | 0 | 44 |
| telegram | Telegram | 22 | 12 | 0 | 0 | 34 |
| youtube | YouTube | 194 | 0 | 0 | 0 | 194 |
| netflix | Netflix | 24 | 122 | 0 | 0 | 146 |
| google-fcm | 谷歌FCM | 21 | 26 | 0 | 0 | 47 |
| github | 节点选择 | 44 | 0 | 0 | 0 | 44 |
| bing | 微软Bing | 3 | 0 | 0 | 0 | 3 |
| onedrive | 微软服务 | 11 | 0 | 0 | 0 | 11 |
| microsoft | 微软服务 | 714 | 0 | 0 | 0 | 714 |
| **Total** |  | **1226** | **160** | **1** | **6** | **1393** |

## MetaCubeX candidate differences

| Provider | Candidate | Mode | Added | Missing from candidate |
| --- | --- | --- | ---: | ---: |
| apple-ai | meta-apple-intelligence | audit | 0 | 8 |
| google-fcm | meta-google-fcm | union | 3 | 9 |
| bing | meta-bing | audit | 38 | 0 |

## Shadowrocket

- Template: `Shadowrocket.template.conf`
- Provider lists: 15
- GEOSITE lists: 10
- Rules: 113804
