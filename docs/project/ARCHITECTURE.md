# VaultForge — Mimari

## Genel Bakış

VaultForge, Dropbox/Google Drive'un evrimsel varyantı olarak NestJS + Prisma + PostgreSQL backend ve Next.js App Router frontend ile inşa edilmiştir.

```
┌─────────────┐     NEXT_PUBLIC_API_URL     ┌──────────────────┐
│  Next.js    │ ──────────────────────────► │  NestJS API      │
│  Frontend   │         /api prefix          │  (port 5125)     │
│  (4125)     │ ◄────────────────────────── │                  │
└─────────────┘         JWT Bearer           └────────┬─────────┘
                                                      │
                                                      ▼
                                             ┌──────────────────┐
                                             │  PostgreSQL      │
                                             │  (Prisma ORM)    │
                                             └──────────────────┘
```

## Veritabanı İlişkileri

```
Organization (Bulut Depolama Şirketi) ──┬── Board (Dosya Kasası) ── Column ── Issue (Dosya Sürümü) ──┬── Comment
                                        │                                                            ├── IssueLabel ── Label
                                        ├── TeamMember                                               ├── Dependency (Paylaşım link)
                                        ├── Sprint (Senkron Oturumu) ── SprintIssue                   └── Ceremony (Paylaşım İptal Review)
                                        ├── TriageRule (Auto-Merge Kuralları)
                                        └── AuditLog
```

## Backend Modülleri

| Modül | Sorumluluk |
|-------|------------|
| `auth` | JWT login/register, @HttpCode(200) login |
| `triage` | **Mutasyon 1:** Senkron çakışma inbox, vault kümeleme, auto-merge kuralları |
| `cycle-analytics` | **Mutasyon 2:** İzin maruziyet ısı haritası, over-share score forecast |
| `dependencies` | **Mutasyon 3:** Paylaşım cascade radar, iptal etki simulator |
| `boards` | Dosya kasası yönetimi |
| `issues` | Dosya sürüm kartları |
| `sprints` | Senkron oturumu planlama |
| `organizations` | Org CRUD, plan tier limits |
| `settings` | Org ayarları, AI merge kredileri |
| `dashboard` | Vault ops KPI istatistikleri |

## API Endpoints (Mutasyonlar)

| Endpoint | Açıklama |
|----------|----------|
| `GET /api/triage/inbox` | Senkron çakışma kuyruğu |
| `GET /api/cycle-analytics/heatmap` | İzin maruziyet severity heatmap |
| `GET /api/dependencies/radar` | Paylaşım cascade grafiği |
| `GET /api/dependencies/blast-radius/:id` | Paylaşım iptali cascade etkisi |
| `GET /api/health` | Sağlık kontrolü |

## Frontend Layout

| Route | Açıklama |
|-------|----------|
| `/` | Landing page |
| `/login`, `/register` | Kimlik doğrulama |
| `/dashboard` | KPI özeti |
| `/dashboard/triage` | Senkron çakışma inbox (Mutasyon 1) |
| `/dashboard/cycle-heatmap` | İzin maruziyet ısı haritası (Mutasyon 2) |
| `/dashboard/dependencies` | Paylaşım cascade radarı (Mutasyon 3) |
| `/dashboard/boards` | Dosya kasaları |
| `/dashboard/issues` | Dosya sürümleri |
| `/dashboard/settings` | Plan tier, krediler, billing |

## Tasarım Sistemi

Stitch API project `6704871488673740733` — **Obsidian Teal & Coral Rose**:
- Background: `#0C1222`
- Surface: `#162032`
- Primary: `#FF6B6B`
- Secondary: `#20B2AA`
- DM Sans + IBM Plex Mono

## Port Yapılandırması

| Ortam | Backend | Frontend |
|-------|---------|----------|
| Yerel | 5125 | 4125 |
| Production | 8080 (Railway) | Vercel |

## CORS

`backend/src/main.ts` bootstrap() içinde wildcard `origin: '*'` ile global CORS etkin.
