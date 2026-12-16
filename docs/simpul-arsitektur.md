# Simpul — Dokumen Arsitektur Repositori (`simpul-arsitektur.md`)

Dokumen ini menjelaskan **arsitektur perangkat lunak Simpul** secara mendalam, berfokus pada **struktur repositori idiomatik Laravel Go**, **aturan ketergantungan antar-lapisan**, serta **bagaimana satu file berinteraksi dengan file lainnya** di dalam repositori ini.

Referensi pendamping:
- Kebutuhan produk & palet warna MP076: [simpul-brief.md](./simpul-brief.md)
- Keputusan teknologi, keamanan, & performance budget: [simpul-tech-stack.md](./simpul-tech-stack.md)

---

## 1. Gambaran Arsitektur Sistem (High-Level)

```mermaid
flowchart TB
    subgraph Browser["Browser Pengguna (Svelte 5 + Inertia.js + CSS MP076)"]
        UI_App["app.ts & Inbox.svelte"]
        UI_AI["AiDraftPopover.svelte"]
        UI_WS["ws.ts (WebSocket Client)"]
        UI_HUD["DevPerfHud.svelte (Dev Only)"]
    end

    subgraph Core["Simpul Core Binary (Laravel Go - Go 1.27.5+ net/http & Goroutines)"]
        Boot["main.go, bootstrap/app.go & services/services.go"]
        Routes["routes/web.go, api.go, channels.go"]
        MW["middleware/* (Auth, CSRF, CSP, Server-Timing)"]
        Handlers["handlers/* (Adaptor Tipis Laravel Go)"]
        Actions["actions/* (Use Cases)"]
        Workflows["workflows/* & jobs/*"]
        Hub["events/broadcast.go (WS Hub)"]
        Vault["internal/vault (AES-256-GCM)"]
        MemSvc["internal/memory (Chunker, Embedder, Retriever)"]
        CLISvc["internal/cli (PromptGuard, SandboxRunner, EgressProxy, ProxyRelay, StreamParser)"]
        ConnMgr["internal/connectors (Registry & Native Workers)"]
        IPCClient["internal/ipc (Unix Socket + SO_PEERCRED UID/GID + HMAC)"]
        MediaSvc["internal/storage (os.Root Private Disk + Magic-Byte)"]
    end

    subgraph Storage["Penyimpanan Lokal"]
        PG["PostgreSQL 17-19 + pgvector v1.0.0 + tsvector"]
        Disk["storage/app/private/ (os.Root + UUIDv7)"]
    end

    subgraph Sandbox["Isolasi Eksekusi (Native: bwrap --unshare-net + TCP-to-Unix Relay + Egress Proxy | Docker: internal:true Container)"]
        CLIProc["claude >=2.1.337 / gemini-cli >=0.39.1 (Zero-Tool / Policy Engine, BYOK API/Platform, stream-json)"]
        PDFProc["Subproses Ekstraksi PDF (pdfcpu >= v0.16.4, zero-env, zero-net, rlimit + timeout)"]
    end

    subgraph Sidecars["On-Demand Sidecar Processes (go.mod & Binary Terpisah - Unix Domain Socket)"]
        SC_WA["sidecars/whatsapp-web (whatsmeow GPL-3.0)"]
        SC_Meta["sidecars/meta (pkg/messagix AGPLv3 - IG & FB)"]
        SC_LI["sidecars/linkedin (pkg/linkedingo AGPLv3)"]
        SC_X["sidecars/twitter (pkg/twittermeow AGPLv3)"]
        SC_TH["sidecars/threads (Python/TS Opsional - molkex/threads-private-api)"]
        SC_TT["sidecars/tiktok-playwright (Python + Playwright Opsional)"]
    end

    UI_App -->|"HTTP / Inertia v3"| Routes
    UI_AI -->|"POST /ai/drafts"| Routes
    Hub -->|"WebSocket Live Props & CLI Stream"| UI_WS
    Boot --> Routes --> MW --> Handlers --> Actions

    Actions --> Vault
    Actions --> MemSvc
    Actions --> CLISvc
    Actions --> ConnMgr
    Actions --> MediaSvc
    Actions --> Hub
    Actions --> Workflows

    MemSvc --> PG
    MemSvc -->|"Subproses singkat (rlimit + timeout)"| PDFProc
    Actions --> PG
    MediaSvc --> Disk
    CLISvc -->|"bwrap --unshare-net + ProxyRelay + Egress Proxy / Docker internal:true"| CLIProc
    ConnMgr --> IPCClient
    IPCClient <-->|"Unix Socket + SO_PEERCRED + HMAC"| SC_WA
    IPCClient <-->|"Unix Socket + SO_PEERCRED + HMAC"| SC_Meta
    IPCClient <-->|"Unix Socket + SO_PEERCRED + HMAC"| SC_LI
    IPCClient <-->|"Unix Socket + SO_PEERCRED + HMAC"| SC_X
    IPCClient <-->|"Unix Socket + SO_PEERCRED + HMAC"| SC_TH
    IPCClient <-->|"Unix Socket + SO_PEERCRED + HMAC"| SC_TT
```

---

## 2. Struktur Pohon Repositori Lengkap

Struktur ini mengikuti konvensi resmi **Laravel Go** (`main.go`, `bootstrap/app.go`, `services/services.go`, `routes/`, `handlers/`, `middleware/`, `models/`, `database/`, `resources/`, `storage/`, `tests/`) dipadukan dengan isolasi domain Go murni (`internal/`) dan proses sidecar terpisah dengan `go.mod` masing-masing (`sidecars/`).

```text
simpul/
├── main.go                                 # Entry point biner utama (CLI serve, migrate, worker, bench, proxy-relay)
├── go.mod                                  # Dependensi Go utama (go 1.27.5+, pgx/v5 >= v5.9.0, go.laravel.com)
├── go.sum
├── .env.example                            # Template konfigurasi (DB, MASTER_KEY, API Keys, CLI paths, Embedder)
├── package.json                            # Dependensi frontend (Svelte >=5.55.7, @inertiajs/svelte v3+, Vite >=8.3.7, Vitest, Playwright)
├── vite.config.ts                          # Konfigurasi Vite 8 (server.host: '127.0.0.1') + Rolldown bundle budget check
├── tsconfig.json                           # TypeScript strict config
├── AGENTS.md                               # Guardrail & panduan konvensi kode untuk AI coding agents
│
├── bootstrap/
│   └── app.go                              # Merakit aplikasi Laravel Go & mendaftarkan laravel.BuildServices(services.New)
│
├── services/
│   └── services.go                         # Container layanan DI Laravel Go (DB, Vault, Connectors, CLI Runner, MediaStore)
│
├── config/
│   ├── app.go                              # Konfigurasi umum, mode dev/prod, security headers
│   ├── database.go                         # Konfigurasi pool pgx/v5 (>= v5.9.0) & pgvector v1.0.0
│   ├── connectors.go                       # Aktivasi per platform (Wave 1-3), path Unix socket, rate limits
│   ├── ai.go                               # Path biner claude/gemini, mode sandbox (bwrap/docker), timeout, embedder config
│   └── storage.go                          # Path private disk (os.Root), batas ukuran upload, MIME allowlist
│
├── routes/
│   ├── web.go                              # Rute halaman Inertia v3 (Inbox, Memori, Kanal, Pengaturan, Auth)
│   ├── api.go                              # Rute webhook resmi (WA Cloud, Telegram, Meta, Threads) & JSON API Mobile-ready
│   └── channels.go                         # Otorisasi channel WebSocket privat (inbox.{user}, ai.draft.{session})
│
├── middleware/                             # Middleware HTTP Laravel Go
│   ├── auth.go                             # Verifikasi session cookie HttpOnly/SameSite=Strict & 2FA state
│   ├── security_headers.go                 # CSP nonce, HSTS, X-Frame-Options, Referrer-Policy
│   ├── csrf.go                             # Validasi token CSRF untuk mutasi Inertia/form
│   ├── rate_limit.go                       # Pembatasan rate login, AI draft, dan webhook
│   ├── inertia_shared.go                   # Shared props global (user, tema, status kanal aktif)
│   └── server_timing.go                    # Menyuntik header Server-Timing untuk Dev Perf HUD (APP_ENV=local)
│
├── handlers/                               # Lapisan HTTP Handler Laravel Go (Adaptor tipis ke actions/)
│   ├── auth_handler.go                     # Login Argon2id, Passkey/WebAuthn, TOTP 2FA, Logout
│   ├── inbox_handler.go                    # Render daftar percakapan & pesan (Inertia + deferred/live props)
│   ├── message_handler.go                  # Kirim balasan (hasil klik Oke/Revisi atau ketik manual) & tandai baca
│   ├── ai_draft_handler.go                 # Trigger klik-kanan AI, toggle konteks, batalkan stream, audit
│   ├── memory_handler.go                   # CRUD Memori (teks, upload file, konfigurasi sync DB eksternal)
│   ├── channel_handler.go                  # Hubungkan/putuskan 9 platform (QR WA, OAuth Email, Sidecar toggle)
│   ├── webhook_handler.go                  # Penerima webhook terverifikasi HMAC (WA Cloud, Meta, Telegram, Threads)
│   ├── media_handler.go                    # Proxy unduhan lampiran aman (CSP sandbox + nosniff)
│   └── devtools_handler.go                 # Endpoint metrik pprof/perf khusus APP_ENV=local (diblokir di prod)
│
├── actions/                                # Orkestrasi Use Case (1 file = 1 aksi bisnis utama)
│   ├── ingest_incoming_message.go          # Normalisasi pesan masuk -> simpan DB -> simpan media -> broadcast WS
│   ├── send_outgoing_message.go            # Validasi -> rute ke connector -> simpan status -> broadcast WS
│   ├── generate_reply_options.go           # Ambil Memori (+opsional historis) -> jalankan CLI sandbox -> stream WS
│   ├── ingest_memory_source.go             # Ekstrak teks (PDF via subproses) -> chunk -> embed -> upsert pgvector
│   ├── sync_external_memory_db.go          # Tarik snapshot read-only dari DB produk/identitas milik user
│   ├── connect_channel_account.go          # Enkripsi kredensial lewat Vault -> mulai worker/sidecar
│   └── manage_sidecar_lifecycle.go         # Start/stop/healthcheck proses sidecar on-demand
│
├── models/                                 # Struct entitas database & relasi (plain Go structs)
│   ├── user.go                             # User, PasskeyCredential, TotpSecret
│   ├── channel_account.go                  # Akun terhubung per platform + ciphertext kredensial
│   ├── conversation.go                     # Thread percakapan lintas platform + default AI scope
│   ├── message.go                          # Pesan terstandardisasi + metadata platform + status kirim
│   ├── attachment.go                       # Metadata lampiran (UUID disk, MIME terverifikasi, ukuran)
│   ├── memory_source.go                    # Sumber Memori (text/file/external_db + embedding_model/dim)
│   ├── memory_chunk.go                     # Potongan teks + kolom vector(pgvector) + tsvector
│   ├── ai_draft_session.go                 # Jejak sesi klik-kanan AI, scope, opsi jawaban, pilihan user
│   └── audit_log.go                        # Log keamanan (login, koneksi kanal, eksekusi CLI, akses media)
│
├── events/
│   ├── types.go                            # Definisi event domain (MessageReceived, AiDraftDelta, ChannelStatus)
│   └── broadcast.go                        # Adapter ke WebSocket Hub Laravel Go
│
├── jobs/
│   ├── embed_chunks_job.go                 # Queue job pembangkitan vektor embedding asinkron
│   ├── download_media_job.go               # Queue job pengunduhan & sanitasi lampiran dari platform
│   └── send_retry_job.go                   # Queue job retry dengan exponential backoff + jitter
│
├── workflows/
│   ├── backfill_history_workflow.go        # Durable Workflow: sinkronisasi riwayat chat bertahap tahan restart
│   └── external_db_sync_workflow.go        # Durable Workflow: jadwal sinkronisasi read-only DB Memori eksternal
│
├── internal/                               # Inti Domain Go Murni (Bebas dependensi go.laravel.com, mudah diuji)
│   ├── vault/
│   │   ├── envelope.go                     # Envelope Encryption AES-256-GCM (KEK/DEK) & rotasi kunci
│   │   └── keyring.go                      # Pembaca Master Key (env / file permission 0400 / Linux keyring)
│   ├── security/
│   │   ├── ssrf_client.go                  # DialContext anti-SSRF/DNS-rebinding (IPv4/IPv6/CGNAT) + CheckRedirect
│   │   ├── html_sanitizer.go               # Sanitasi HTML email ketat (bluemonday tanpa <style>, blokir <img> remote default)
│   │   └── webauthn.go                     # Wrapper Passkey/WebAuthn & TOTP RFC 6238
│   ├── storage/
│   │   ├── interface.go                    # Kontrak MediaStore (Put, Open, Delete)
│   │   ├── local_private.go                # Implementasi storage/app/private/ terkunci via os.Root (Go 1.27.5+) + UUIDv7
│   │   └── validator.go                    # Deteksi magic-byte MIME (gabriel-vasile/mimetype) & batas ukuran
│   ├── memory/
│   │   ├── extractor.go                    # Ekstraktor .txt/.md/.csv/.json + subproses pdfcpu >= v0.16.4 (zero-env, zero-net, rlimit+timeout)
│   │   ├── chunker.go                      # Pemecah dokumen berbasis batas paragraf & overlap token
│   │   ├── embedder.go                     # Interface Embedder + gemini-embedding-2 (eksplisit output_dimensionality 768/1536), OpenAI, ONNX/Ollama
│   │   ├── retriever.go                    # Hybrid Search SQL (pgvector HNSW <=2000 dim / halfvec + tsvector GIN + RRF)
│   │   └── external_reader.go              # Pembaca read-only aman (allowlist tabel/kolom + anti-SSRF IP check + timeout)
│   ├── cli/
│   │   ├── types.go                        # Kontrak CLIRunner, DraftRequest, StructuredReplyOption
│   │   ├── prompt_guard.go                 # Pembungkus anti prompt-injection (nonce delimiter + budget token)
│   │   ├── egress_proxy.go                 # Egress HTTPS CONNECT allowlist proxy via Unix socket (hanya API AI resmi + anti-SSRF)
│   │   ├── proxy_relay.go                  # Helper in-sandbox (sub-perintah `simpul proxy-relay`): bind tcp4 127.0.0.1:0 -> Unix socket host -> HTTPS_PROXY
│   │   ├── sandbox_runner.go               # Runner isolasi: bwrap --unshare-net + proxy-relay (Native) / Docker internal:true + tmpfs HOME & cwd kosong tanpa .env
│   │   ├── claude_adapter.go               # Preflight >=v2.1.337, argumen (--include-partial-messages, --strict-mcp-config --mcp-config empty), parser & fail-closed exit code 1
│   │   ├── gemini_adapter.go               # Preflight >=v0.39.1 (CVE-2026-12537), suntik Policy Engine TOML (.gemini/policies/ deny) + settings.json (mcpServers:{}) & parser
│   │   └── schema_validator.go             # Validasi JSON Schema ketat atas output opsi jawaban AI
│   ├── ipc/
│   │   ├── protocol.go                     # Frame NDJSON + HMAC-SHA256 + timestamp window (±30s) + replay cache UUIDv7
│   │   ├── unix_client.go                  # Klien IPC Core (cek dir 0700/0750, sock 0600/0660, SO_PEERCRED UID/GID tanpa reject Pid==0 + HMAC handshake)
│   │   └── unix_server.go                  # Library server IPC bersama (bebas copyleft) untuk seluruh sidecar Go
│   └── connectors/
│       ├── interface.go                    # Kontrak universal Connector + NormalizedMessage + OutgoingMessage
│       ├── registry.go                     # Pendaftaran & routing 9 platform (Wave 1-3) + circuit breaker
│       ├── wave1_email/
│       │   ├── imap_worker.go              # Sinkronisasi IDLE/polling IMAP (emersion/go-imap/v2) + OAuth2
│       │   └── smtp_sender.go              # Pengiriman email terotentikasi (emersion/go-smtp)
│       ├── wave1_telegram/
│       │   ├── mtproto_worker.go           # Akun personal Telegram (gotd/td)
│       │   └── bot_adapter.go              # Official Telegram Bot API
│       ├── wave1_whatsapp/
│       │   ├── cloud_api_adapter.go        # Official Meta WhatsApp Cloud API (Native)
│       │   └── sidecar_proxy.go            # Proxy IPC ke sidecars/whatsapp-web (isolasi GPL-3.0)
│       ├── wave2_meta/
│       │   ├── graph_api_adapter.go        # Official Meta Graph API (IG & FB Bisnis)
│       │   └── sidecar_proxy.go            # Proxy IPC ke sidecars/meta (IG & FB Personal)
│       ├── wave2_linkedin/
│       │   └── sidecar_proxy.go            # Proxy IPC ke sidecars/linkedin
│       ├── wave2_twitter/
│       │   ├── official_api_adapter.go     # Official X API v2
│       │   └── sidecar_proxy.go            # Proxy IPC ke sidecars/twitter
│       └── wave3_social/
│           ├── threads_adapter.go          # Official Threads API (reply/mentions) + proxy sidecar opsional
│           └── tiktok_adapter.go           # Official TikTok Business API (non-EEA/UK/CH) + proxy sidecar Playwright
│
├── sidecars/                               # Proses Terisolasi On-Demand (go.mod & lisensi terpisah dari Core)
│   ├── whatsapp-web/                       # go.mod terpisah (tulir/whatsmeow + libsignal GPL-3.0) <-> internal/ipc
│   │   ├── go.mod
│   │   └── cmd/main.go
│   ├── meta/                               # go.mod terpisah (mautrix/meta pkg/messagix AGPLv3) <-> internal/ipc
│   │   ├── go.mod
│   │   └── cmd/main.go
│   ├── linkedin/                           # go.mod terpisah (mautrix/linkedin pkg/linkedingo AGPLv3) <-> internal/ipc
│   │   ├── go.mod
│   │   └── cmd/main.go
│   ├── twitter/                            # go.mod terpisah (mautrix/twitter pkg/twittermeow AGPLv3) <-> internal/ipc
│   │   ├── go.mod
│   │   └── cmd/main.go
│   ├── threads/                            # Sidecar Python/TS opsional (molkex/threads-private-api, Docker profile)
│   │   ├── pyproject.toml
│   │   └── src/main.py                     # Server Unix Socket sesuai internal/ipc/protocol.go
│   └── tiktok-playwright/                  # Sidecar Python + Playwright opsional (qiyascc/tiksocket, Docker profile)
│       ├── pyproject.toml
│       └── src/main.py                     # Server Unix Socket sesuai internal/ipc/protocol.go + manual CAPTCHA handoff
│
├── database/
│   ├── migrations/                         # Migrasi PostgreSQL forward-only (ekstensi vector, tabel, indeks HNSW/GIN)
│   ├── factories/                          # Factory data uji untuk go test & benchmark
│   └── seeders/                            # Seeder awal (akun admin dev, contoh Memori)
│
├── resources/
│   ├── css/
│   │   ├── tokens-mp076.css                # CSS Custom Properties MP076 (Day Mode & [data-theme="dark"])
│   │   ├── base.css                        # Reset ringan, tipografi, fokus aksesibilitas
│   │   └── components.css                  # Styling komponen inbox, popover klik-kanan, badge kanal
│   └── js/
│       ├── app.ts                          # Entry point Inertia v3 + Svelte 5 (mount()) + inisialisasi tema MP076
│       ├── types/
│       │   ├── models.ts                   # Tipe TypeScript sinkron dengan models/*.go
│       │   └── events.ts                   # Kontrak payload WebSocket (pesan baru, delta CLI)
│       ├── lib/
│       │   ├── ws.ts                       # Klien WebSocket + auto-reconnect + dispatch ke Svelte runes
│       │   ├── theme.ts                    # Toggle Day/Night Mode MP076 (persist localStorage + prefers-color-scheme)
│       │   └── perf.ts                     # Pengumpul metrik client (WS RTT, TTFT CLI, Server-Timing) — dev only
│       ├── layouts/
│       │   └── AppShell.svelte             # Shell 3 kolom minim distraksi (Sidebar Kanal, Daftar Chat, Panel Pesan)
│       ├── components/
│       │   ├── MessageList.svelte          # Virtual list percakapan + penanganan klik kanan (oncontextmenu)
│       │   ├── ContextMenu.svelte          # Menu klik-kanan pesan ("Buat Opsi Jawaban AI", Salin, Tandai)
│       │   ├── AiDraftPopover.svelte       # Streaming live opsi jawaban AI + toggle Memori/Historis + tombol Oke/Revisi
│       │   ├── ReplyComposer.svelte        # Editor balasan (terisi otomatis saat user klik Revisi)
│       │   ├── EmailSandboxFrame.svelte    # Render email HTML di <iframe sandbox=""> (CSP img-src 'self' data: + tombol muat gambar eksternal)
│       │   └── DevPerfHud.svelte           # Overlay performa (di-import kondisional khusus import.meta.env.DEV)
│       └── pages/
│           ├── Auth/Login.svelte           # Login Password + Passkey + TOTP 2FA
│           ├── Inbox/Index.svelte          # Halaman utama pesan universal 9 platform
│           ├── Memory/Index.svelte         # Manajemen Memori (teks, upload file, sync DB eksternal)
│           ├── Channels/Index.svelte       # Pengaturan & status koneksi 9 platform + toggle sidecar
│           └── Settings/Index.svelte       # Pengaturan CLI (Claude/Gemini API/Platform), embedder, tema, & keamanan
│
├── public/
│   └── build/                              # Output build Vite 8 (di-embed ke binary Go saat produksi)
├── storage/
│   ├── app/private/                        # Penyimpanan file & lampiran terisolasi (os.Root + UUIDv7)
│   └── run/                                # Direktori Unix Domain Socket (Native: 0700/0600; Docker: UID 10001/10002, GID 10000, 0750/0660)
├── tests/
│   ├── feature/                            # Tes integrasi HTTP, Inertia, Auth, Webhook, AI Draft
│   ├── security/                           # Tes prompt-injection, SSRF/DNS-rebinding, PDF timeout, MIME polyglot, Vault, & SSE via ProxyRelay/EgressProxy (Bun & Node/undici)
│   └── e2e/                                # Tes Playwright (klik-kanan AI, streaming, tema MP076)
├── benchmarks/
│   ├── go/                                 # Benchmark mikro (pgvector search, IPC throughput, sandbox overhead)
│   └── k6/                                 # Skrip load test HTTP & WebSocket concurrency
├── deploy/
│   ├── apparmor/                           # Profil /etc/apparmor.d/bwrap untuk Ubuntu 24.04+ (mode Native)
│   ├── systemd/                            # Unit simpul.service & simpul-sidecar@.service
│   └── docker/                             # Dockerfile multi-stage + docker-compose.yml (Core + simpul-ai-runner + profiles)
└── docs/
    ├── simpul-brief.md
    ├── simpul-tech-stack.md
    ├── simpul-arsitektur.md
    └── simpul-riset-validasi-2026.md
```

---

## 3. Aturan Ketergantungan Antar-Lapisan (*Dependency Rules*)

Untuk mencegah *circular dependency*, mempermudah *testing*, dan menjaga batas keamanan tetap tegas, ketergantungan import di dalam repositori ini bersifat **satu arah (unidirectional)**:

```mermaid
flowchart LR
    Frontend["resources/js/* (Svelte 5)"] -->|"HTTP / Inertia v3 / WS"| Routes["routes/*, middleware/* & handlers/*"]
    Routes --> Actions["actions/* & workflows/*"]
    Actions --> Models["models/*"]
    Actions --> Internal["internal/* (Domain Go Murni)"]
    Internal --> Models
    Sidecars["sidecars/* (go.mod terpisah)"] -->|"Hanya import"| IPC["internal/ipc/protocol.go"]
```

### Larangan Tegas (Ditegakkan via `golangci-lint` / `depguard`)
1. `internal/*` **DILARANG** meng-import `handlers/*`, `middleware/*`, atau paket `go.laravel.com` — menjaga inti domain tetap portabel dan terisolasi dari perubahan beta framework.
2. `handlers/*` **DILARANG** memanggil `internal/vault`, `internal/cli`, atau `internal/connectors` secara langsung — seluruh orkestrasi harus melewati `actions/*` agar *audit logging*, otorisasi, dan transaksi database konsisten.
3. `sidecars/*` **DILARANG** meng-import `database/*`, `models/*`, atau `internal/vault/*`, serta **WAJIB** menggunakan `go.mod` terpisah agar lisensi copyleft (GPL-3.0 / AGPLv3) tidak mengontaminasi Core Binary; seluruh pertukaran data wajib melewati `internal/ipc`.
4. `resources/js/components/DevPerfHud.svelte` **DILARANG** di-import secara statis di luar cabang `if (import.meta.env.DEV)` agar tereliminasi total dari bundle produksi.

---

## 4. Matriks Interaksi File-ke-File

Tabel berikut memetakan secara eksplisit **bagaimana satu file memanggil atau berinteraksi dengan file lainnya** di repositori ini.

### A. Bootstrapping & Siklus Request HTTP

| File Sumber | Berinteraksi Dengan | Mekanisme / Kontrak | Tujuan & Data yang Dipertukarkan |
| :--- | :--- | :--- | :--- |
| `main.go` | `bootstrap/app.go` | Pemanggilan fungsi `bootstrap.NewApp(ctx)` | Membaca argumen CLI (`serve`, `migrate`, `worker`) dan menjalankan siklus hidup server |
| `bootstrap/app.go` | `services/services.go`, `config/*.go`, `routes/*.go` | `laravel.BuildServices(services.New)` | Merakit container DI (pool `pgx`, Master Key Vault, Registry 9 konektor, CLI Sandbox Runner, `os.Root` MediaStore) dan mendaftarkan seluruh rute & middleware |
| `routes/web.go` | `middleware/*.go`, `handlers/*.go` | Pendaftaran handler `net/http` | Memasang rantai middleware (`security_headers` -> `server_timing` -> `auth` -> `csrf` -> `inertia_shared`) sebelum masuk ke handler |
| `routes/api.go` | `handlers/webhook_handler.go`, `middleware/rate_limit.go` | Pendaftaran endpoint JSON/Webhook | Menerima event masuk dari Meta Cloud API, Telegram Bot, Threads, serta menyiapkan jalur API untuk Mobile |
| `middleware/inertia_shared.go` | `models/user.go`, `internal/connectors/registry.go` | Membaca konteks request (`laravel.ServicesOf`) | Menyisipkan status autentikasi, tema aktif, dan ringkasan status koneksi 9 kanal ke setiap respon Inertia |

### B. Alur Inbox, Pesan Masuk & Pesan Keluar

| File Sumber | Berinteraksi Dengan | Mekanisme / Kontrak | Tujuan & Data yang Dipertukarkan |
| :--- | :--- | :--- | :--- |
| `internal/connectors/wave1_*/...` & `*/sidecar_proxy.go` | `actions/ingest_incoming_message.go` | Callback `OnMessage(ctx, NormalizedMessage)` | Menyerahkan pesan terstandardisasi (pengirim, isi teks, daftar URL/byte lampiran, ID eksternal) ke inti aplikasi |
| `handlers/webhook_handler.go` | `internal/connectors/registry.go`, `actions/ingest_incoming_message.go` | Verifikasi tanda tangan HMAC webhook -> `Execute()` | Memvalidasi webhook resmi sebelum memicu proses ingesti pesan masuk |
| `actions/ingest_incoming_message.go` | `models/conversation.go`, `models/message.go`, `jobs/download_media_job.go`, `events/broadcast.go` | Transaksi SQL `pgx` + enqueue job + publish event | Deduplikasi `external_message_id`, menyimpan pesan ke PostgreSQL, mengantrekan pengunduhan lampiran, lalu menyiarkan `MessageReceived` via WebSocket |
| `handlers/message_handler.go` | `actions/send_outgoing_message.go` | Struct `SendMessageInput` tervalidasi | Menerima teks balasan (hasil klik **Oke**, **Revisi**, atau ketik manual) beserta `ai_draft_session_id` opsional |
| `actions/send_outgoing_message.go` | `internal/connectors/registry.go`, `models/message.go`, `jobs/send_retry_job.go`, `events/broadcast.go` | Memanggil `connector.Send(ctx, OutgoingMessage)` | Mengirim pesan ke platform tujuan; jika gagal sementara (*rate limit/network*), otomatis masuk ke `send_retry_job.go` |

### C. Alur Klik-Kanan AI Copilot & Headless CLI

| File Sumber | Berinteraksi Dengan | Mekanisme / Kontrak | Tujuan & Data yang Dipertukarkan |
| :--- | :--- | :--- | :--- |
| `resources/js/components/MessageList.svelte` | `resources/js/components/ContextMenu.svelte` | Event Svelte (`oncontextmenu` + koordinat kursor & `messageId`) | Menampilkan menu klik kanan tepat pada pesan yang dipilih pengguna |
| `resources/js/components/ContextMenu.svelte` | `resources/js/components/AiDraftPopover.svelte` | State rune Svelte (membuka popover dengan `messageId` & default `contextScope`) | Memicu panel pembuatan opsi jawaban AI dan memberi pilihan toggle `Hanya Memori` vs `Memori + Historis Chat` |
| `resources/js/components/AiDraftPopover.svelte` | `handlers/ai_draft_handler.go`, `resources/js/lib/ws.ts` | `POST /ai/drafts` (mengembalikan `session_id`) + subscribe channel `ai.draft.{session_id}` | Memulai sesi generasi opsi jawaban dan merender *stream* token/kartu opsi secara *live* |
| `handlers/ai_draft_handler.go` | `actions/generate_reply_options.go` | Memulai goroutine terkontrol (`context.WithTimeout`) | Memvalidasi kepemilikan percakapan & `context_scope`, membuat baris `ai_draft_session`, dan mengembalikan `202 Accepted` + `session_id` |
| `actions/generate_reply_options.go` | `internal/memory/retriever.go`, `models/message.go`, `internal/cli/prompt_guard.go`, `internal/cli/sandbox_runner.go`, `internal/cli/egress_proxy.go`, `internal/cli/proxy_relay.go`, `internal/cli/schema_validator.go`, `events/broadcast.go` | Pipeline berurutan + streaming callback | 1. Mengambil top-K chunk Memori relevan via `retriever.go`.<br>2. Hanya membaca historis chat jika `context_scope == "memory_and_history"`.<br>3. Membungkus prompt anti-injection via `prompt_guard.go`.<br>4. Menjalankan `claude >= v2.1.337` / `gemini-cli >= v0.39.1` (BYOK API/Platform) dalam `bwrap --unshare-net` + `proxy_relay.go` (`tcp4 127.0.0.1:0` -> Unix socket `egress_proxy.go`) (Native) atau `simpul-ai-runner` `internal: true` (Docker) via `sandbox_runner.go`.<br>5. Memvalidasi JSON Schema & menyiarkan delta/opsi final via `broadcast.go`. |
| `internal/cli/sandbox_runner.go` | `internal/cli/egress_proxy.go`, `internal/cli/proxy_relay.go`, `internal/cli/claude_adapter.go` / `gemini_adapter.go` | Interface `CLIAdapter` + `bwrap --unshare-net` (`simpul proxy-relay` -> `HTTPS_PROXY=http://127.0.0.1:<port>`) (Native) / runner IPC (Docker) | Menyiapkan `tmpfs` HOME & `cwd` kosong tanpa `.env` + Policy Engine TOML `.gemini/policies/` (`deny`) / `--strict-mcp-config --mcp-config <empty.json>` + relay TCP-to-Unix-socket ke egress allowlist proxy, membaca `stdout` per baris `stream-json` (`--include-partial-messages`), dan meneruskannya ke parser |
| `resources/js/components/AiDraftPopover.svelte` | `handlers/message_handler.go` ATAU `resources/js/components/ReplyComposer.svelte` | Klik **Oke** -> `POST /messages`; Klik **Revisi** -> mengisi props `ReplyComposer.svelte` | Menjamin *Human-in-the-Loop*: kirim langsung saat disetujui atau sunting dahulu sebelum dikirim |

### D. Alur Memori AI, Vault, Media & Sidecar

| File Sumber | Berinteraksi Dengan | Mekanisme / Kontrak | Tujuan & Data yang Dipertukarkan |
| :--- | :--- | :--- | :--- |
| `handlers/memory_handler.go` | `actions/ingest_memory_source.go`, `workflows/external_db_sync_workflow.go` | Command action & trigger workflow | Menerima input teks, unggahan file (PDF/MD/TXT/CSV), atau konfigurasi jadwal sync DB eksternal |
| `actions/ingest_memory_source.go` | `internal/storage/local_private.go`, `internal/memory/extractor.go`, `internal/memory/chunker.go`, `jobs/embed_chunks_job.go` | Pipeline pemrosesan dokumen | Menyimpan file asli via `os.Root` di private disk, mengekstrak teks (khusus PDF via subproses terisolasi `pdfcpu >= v0.16.4`, `env` kosong, tanpa jaringan, + `rlimit`/timeout), memecah chunk, lalu mengantrekan pembuatan vektor |
| `jobs/embed_chunks_job.go` | `internal/memory/embedder.go`, `models/memory_chunk.go` | Batch HTTP API (`gemini-embedding-2` MRL) / lokal -> `INSERT ... vector` | Mengisi kolom `embedding` (`pgvector` <= 2000 dim) dan `search_tsv` (`tsvector`) di PostgreSQL |
| `actions/connect_channel_account.go` | `internal/vault/envelope.go`, `models/channel_account.go`, `actions/manage_sidecar_lifecycle.go` | Enkripsi DEK+KEK -> simpan DB -> aktivasi konektor | Memastikan tidak ada token/sesi/cookie platform yang tersimpan sebagai *plaintext* |
| `internal/connectors/*/sidecar_proxy.go` | `internal/ipc/unix_client.go` -> `sidecars/*/cmd/main.go` | Frame NDJSON lewat `storage/run/<platform>.sock` (`0700`/`0600` + `SO_PEERCRED` + HMAC) | Mengirim perintah `connect`, `send_message`, `healthcheck` dan menerima event `incoming_message` lintas batas proses |
| `handlers/media_handler.go` | `models/attachment.go`, `internal/storage/local_private.go` | Streaming `io.ReadCloser` via `os.Root` + header keamanan | Menyajikan lampiran privat hanya ke pengguna terautentikasi dengan `CSP: sandbox` & `nosniff` |

---

## 5. Alur Interaksi End-to-End (*Sequence Diagrams*)

### Alur 1: Pesan Masuk Real-Time (Platform -> Sidecar/Worker -> Core -> Browser)

```mermaid
sequenceDiagram
    participant Ext as Platform Eksternal (WA/IG/Email/dll)
    participant Conn as Native Worker / Sidecar Process
    participant IPC as internal/ipc/unix_client.go
    participant Act as actions/ingest_incoming_message.go
    participant DB as PostgreSQL 17-19
    participant Hub as events/broadcast.go
    participant Web as Browser (ws.ts -> Inbox.svelte)

    Ext->>Conn: Pesan baru diterima
    alt Sidecar (WA Web & Wave 2/3)
        Conn->>IPC: Frame event "incoming_message" (Unix Socket 0700/0600 + SO_PEERCRED + HMAC)
        IPC->>Act: NormalizedMessage
    else Native Go Worker (Email, Telegram, WA Cloud)
        Conn->>Act: NormalizedMessage (in-process)
    end
    Act->>DB: UPSERT conversation & INSERT message (deduplikasi external_id)
    opt Ada lampiran media
        Act->>DB: Enqueue download_media_job (validasi magic-byte -> os.Root private disk)
    end
    Act->>Hub: Publish MessageReceived event
    Hub-->>Web: Push JSON via WebSocket (Live Props)
    Web->>Web: Update Svelte 5 reactive state tanpa reload halaman
```

### Alur 2: Klik-Kanan Pesan -> Headless CLI AI Copilot -> Oke / Revisi

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant UI as MessageList & AiDraftPopover.svelte
    participant Hdl as handlers/ai_draft_handler.go
    participant Act as actions/generate_reply_options.go
    participant Ret as internal/memory/retriever.go
    participant Grd as internal/cli/prompt_guard.go
    participant Sbx as internal/cli/sandbox_runner.go
    participant CLI as claude / gemini CLI (Zero-Tool)
    participant Hub as events/broadcast.go
    participant Send as actions/send_outgoing_message.go

    User->>UI: Klik kanan pesan -> Pilih "Buat Opsi Jawaban AI"
    User->>UI: Pilih scope ("Hanya Memori" atau "Memori + Historis")
    UI->>Hdl: POST /ai/drafts {message_id, scope, cli_provider}
    Hdl->>Act: Mulai GenerateReplyOptions (async goroutine)
    Hdl-->>UI: 202 Accepted {session_id}
    UI->>Hub: Subscribe WS channel ai.draft.{session_id}

    Act->>Ret: HybridSearch(pesan_target, top_k=6) via pgvector + tsvector
    Ret-->>Act: Potongan Memori relevan + memory_refs
    opt scope == "memory_and_history"
        Act->>Act: Ambil N pesan terakhir dari PostgreSQL (dibatasi token budget)
    end
    Act->>Grd: Susun prompt + delimiter nonce anti prompt-injection
    Grd-->>Act: SafePromptPayload
    Act->>Sbx: Jalankan di bwrap --unshare-net + proxy-relay (127.0.0.1:0 -> Unix socket egress proxy) / simpul-ai-runner internal:true + tmpfs HOME & cwd kosong tanpa .env
    Sbx->>CLI: Kirim prompt via stdin (HTTPS_PROXY=http://127.0.0.1:<port>, BYOK API/Platform, Zero-Tool / Policy Engine TOML deny, --strict-mcp-config)

    loop Live Streaming
        CLI-->>Sbx: Baris JSON stream-json (--include-partial-messages)
        Sbx-->>Act: Parse via claude_adapter / gemini_adapter
        Act->>Hub: Publish AiDraftDelta
        Hub-->>UI: Render progres & opsi balasan secara live
    end

    Act->>Act: Validasi output final via schema_validator.go & simpan ai_draft_session
    Act->>Hub: Publish AiDraftCompleted {options[], memory_refs[]}
    Hub-->>UI: Tampilkan kartu opsi + tombol [Oke (Kirim)] & [Revisi]

    alt User klik "Oke (Kirim)"
        User->>UI: Klik Oke pada Opsi #N
        UI->>Send: POST /messages {conversation_id, body, ai_draft_session_id}
        Send-->>User: Pesan terkirim ke platform asal
    else User klik "Revisi"
        User->>UI: Klik Revisi -> Sunting di ReplyComposer.svelte -> Kirim
        UI->>Send: POST /messages {conversation_id, edited_body, ai_draft_session_id}
        Send-->>User: Pesan hasil revisi terkirim
    end
```

### Alur 3: Ingesti Memori AI & Sinkronisasi Database Eksternal

```mermaid
sequenceDiagram
    actor User as Pengguna
    participant UI as Memory/Index.svelte
    participant Hdl as handlers/memory_handler.go
    participant Act as actions/ingest_memory_source.go
    participant WF as workflows/external_db_sync_workflow.go
    participant ExtDB as DB Produk Eksternal (Read-Only)
    participant Mem as internal/memory/*
    participant PG as PostgreSQL + pgvector

    alt Input Teks atau Upload File (PDF/MD/TXT/CSV)
        User->>UI: Simpan teks / unggah file Memori
        UI->>Hdl: POST /memory/sources
        Hdl->>Act: Execute()
        Act->>Mem: Validasi magic-byte -> os.Root private disk -> extractor.go (PDF via subproses) -> chunker.go
        Act->>PG: Simpan memory_sources (embedding_model/dim) & memory_chunks (pending_embed)
        Act->>Mem: Enqueue embed_chunks_job -> embedder.go (gemini-embedding-2 MRL / lokal)
        Mem->>PG: UPDATE memory_chunks SET embedding (vector), search_tsv (tsvector)
    else Sumber Database Eksternal Terjadwal
        WF->>ExtDB: SELECT allowlisted columns via external_reader.go (anti-SSRF IP check + read-only + timeout)
        ExtDB-->>WF: Snapshot baris berubah (checksum diff)
        WF->>Act: Re-chunk & re-embed hanya baris yang berubah
        Act->>PG: Upsert memory_chunks & indeks HNSW
    end
```

---

## 6. Kontrak Interface Kunci Antar-Modul

Kontrak berikut menjadi perjanjian tetap antar file sehingga tiap modul dapat dikembangkan, di-mock, dan diuji secara terisolasi.

### 1. Kontrak Konektor Universal (`internal/connectors/interface.go`)
```go
type Platform string // "email" | "telegram" | "whatsapp" | "instagram" | "facebook" | "linkedin" | "twitter" | "threads" | "tiktok"

type Connector interface {
    Platform() Platform
    Start(ctx context.Context, creds DecryptedCredentials, onMsg func(NormalizedMessage)) error
    Send(ctx context.Context, msg OutgoingMessage) (SendResult, error)
    Health(ctx context.Context) HealthStatus
    Stop(ctx context.Context) error
}
```

### 2. Kontrak IPC Sidecar (`internal/ipc/protocol.go`)
Seluruh sidecar (`sidecars/whatsapp-web`, `sidecars/meta`, `sidecars/linkedin`, `sidecars/twitter`, `sidecars/threads`, `sidecars/tiktok-playwright`) berbicara dengan Core melalui Unix Domain Socket di direktori `storage/run/` dengan frame *newline-delimited JSON (NDJSON)* ber-autentikasi berlapis:
- **Permission Direktori & Socket:** Mode Native menggunakan direktori `0700` dan file `<platform>.sock` `0600`. Mode Docker Compose menetapkan UID/GID non-root statis eksplisit (Core UID `10001`, Sidecar UID `10002`, GID bersama `10000`) dengan direktori `0750` dan file `.sock` `0660` (tanpa pernah menggunakan UID `0` / `root`).
- **Verifikasi Kernel (`SO_PEERCRED`):** Memeriksa `ucred.Uid` & `ucred.Gid` proses pemanggil terhadap *allowlist* UID/GID resmi saat koneksi diterima. **Aturan Wajib Docker Compose:** Lintas container dengan PID namespace terisolasi, kernel Linux menerjemahkan `ucred.Pid` menjadi `0` sementara `ucred.Uid` dan `ucred.Gid` tetap valid — sehingga `internal/ipc/unix_client.go` & `unix_server.go` **wajib hanya memvalidasi `Uid`/`Gid`** dan **tidak boleh menolak koneksi karena `ucred.Pid == 0`**.
- **Anti-Replay:** Setiap frame wajib memiliki `timestamp` dalam jendela **±30 detik** dan `id` (UUIDv7) unik yang diverifikasi terhadap *replay cache* sementara.
```json
{
  "id": "0194f2c1-...",
  "type": "command | event | response",
  "method": "connect | send_message | incoming_message | healthcheck",
  "timestamp": 1797345000,
  "hmac": "<hex-hmac-sha256>",
  "payload": {}
}
```

### 3. Kontrak Output Terstruktur Headless CLI (`internal/cli/schema_validator.go`)
Output final dari `claude` atau `gemini` CLI **wajib** memenuhi skema JSON berikut sebelum diteruskan sebagai opsi final ke UI:
```json
{
  "summary": "Ringkasan 1 kalimat maksud pesan masuk",
  "detected_intent": "pertanyaan_harga | keluhan | follow_up | umum",
  "options": [
    {
      "id": "opt_1",
      "tone": "ringkas",
      "label": "Singkat & Langsung",
      "reply_text": "Teks draf balasan siap kirim...",
      "used_memory_ids": ["mem_chunk_uuid_1"]
    }
  ]
}
```

---

## 7. Skema Data Inti (Entity Relationship)

```mermaid
erDiagram
    users ||--o{ passkeys : "memiliki"
    users ||--o{ channel_accounts : "menghubungkan"
    users ||--o{ memory_sources : "mengelola"
    users ||--o{ audit_logs : "mencatat"

    channel_accounts ||--o{ conversations : "memiliki"
    conversations ||--o{ messages : "berisi"
    messages ||--o{ attachments : "melampirkan"
    messages ||--o{ ai_draft_sessions : "menjadi_target"

    memory_sources ||--o{ memory_chunks : "dipecah_menjadi"

    users {
        uuid id PK
        string email UK
        string password_hash
        text totp_secret_enc
        timestamp created_at
    }
    channel_accounts {
        uuid id PK
        uuid user_id FK
        string platform
        string mode
        bytea encrypted_dek
        bytea encrypted_credentials
        string status
    }
    conversations {
        uuid id PK
        uuid channel_account_id FK
        string external_thread_id
        string contact_name
        string default_ai_scope
        timestamp last_message_at
    }
    messages {
        uuid id PK
        uuid conversation_id FK
        string external_message_id
        string direction
        text body_plain
        text body_html_sanitized
        string delivery_status
        timestamp sent_at
    }
    attachments {
        uuid id PK
        uuid message_id FK
        uuid disk_uuid
        string verified_mime
        bigint size_bytes
    }
    memory_sources {
        uuid id PK
        uuid user_id FK
        string source_type
        string title
        string embedding_model
        int embedding_dim
        jsonb sync_config_enc
        timestamp last_synced_at
    }
    memory_chunks {
        uuid id PK
        uuid memory_source_id FK
        text content
        tsvector search_tsv
        vector embedding
    }
    ai_draft_sessions {
        uuid id PK
        uuid target_message_id FK
        string cli_provider
        string context_scope
        jsonb options_json
        string selected_option_id
        int ttft_ms
        timestamp created_at
    }
```

---

## 8. Integrasi DevTools & Performance Testing di Repositori

Agar pengujian performa terintegrasi langsung tanpa mengotori *production build*:
1. **Server Timing & Profiling (`APP_ENV=local`):**
   - `middleware/server_timing.go` mengukur durasi handler, query DB, dan IPC lalu mengirim header standar `Server-Timing: app;dur=12.4, db;dur=3.1`.
   - `handlers/devtools_handler.go` mendaftarkan endpoint `net/http/pprof` dan metrik goroutine hanya pada `127.0.0.1` ketika `APP_ENV=local` (kompilasi/kondisi blokir keras saat `APP_ENV=production`).
2. **Client Dev Perf HUD:**
   - `resources/js/lib/perf.ts` membaca header `Server-Timing`, mencatat RTT ping WebSocket dari `ws.ts`, dan menghitung *Time-to-First-Token (TTFT)* dari event `AiDraftDelta` pertama.
   - `resources/js/layouts/AppShell.svelte` memuat `DevPerfHud.svelte` secara dinamis hanya jika `import.meta.env.DEV === true`.
3. **Otomasi Benchmark & Regression Gate:**
   - `benchmarks/go/*_bench_test.go`: benchmark mikro untuk `internal/vault`, `internal/memory/retriever.go`, `internal/ipc`, dan `internal/cli/sandbox_runner.go`.
   - `benchmarks/k6/*.js`: skrip *load test* untuk lonjakan pesan WebSocket dan pembacaan inbox konkuren.
   - `tests/security/*_test.go`: rangkaian uji regresi keamanan otomatis (*prompt injection payload*, *SSRF/DNS-rebinding private IP*, *PDF timeout/DoS*, *SVG/polyglot MIME upload*, verifikasi dekripsi gagal jika Master Key salah, serta verifikasi **SSE streaming `claude` (Bun) & `gemini` (Node/undici) melewati `proxy_relay.go` + `egress_proxy.go`** untuk mendeteksi regresi bug *hang* HTTP `CONNECT`).
