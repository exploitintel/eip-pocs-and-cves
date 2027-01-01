<p align="center">
  <a href="https://exploit-intel.com"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/exploitintel/exploitintel@main/.github/assets/eip-hero-banner.png">
    <img src="https://cdn.jsdelivr.net/gh/exploitintel/exploitintel@bba64b7c4f65c8d1a5c6ee7d8f43c68b23283790/.github/assets/eip-hero-banner-light.svg" alt="Exploit Intelligence Platform" width="100%">
  </picture></a>
</p>

<h1 align="center">EIP PoCs and CVEs (2026)</h1>

<p align="center"><strong>CVE-focused PoC material, labs, and source-backed research published in 2026 from Exploit Intel workflows.</strong></p>

<p align="center">
  <a href="https://exploit-intel.com"><img src="https://img.shields.io/badge/Exploit_Intel-platform-1689d8.svg" alt="Exploit Intelligence Platform"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16b8c4.svg" alt="MIT License"></a>
</p>

> **2027 archive:** Research packages published in 2027 live in [`exploitintel/eip-pocs-and-cves-2027`](https://github.com/exploitintel/eip-pocs-and-cves-2027).

This repository publishes packages from [Forge v4](https://github.com/exploitintel/eip-cve-public-v4), CVEForge, and PocSmith.

Each directory groups the material produced for one CVE: source-backed analysis,
Docker lab definitions, PoC code, recorded test results, fix assessment, and any
bypass research. Exact contents vary by target, so the per-CVE README is the
authority for setup, scope, and observed results.

Treat every script, container, and acquired dependency as untrusted offensive
security material. Review it before use and run it only in an isolated
environment that you own or are explicitly authorized to test.

**Browse:** [CVE index](#cve-index) | [Package layout](#typical-package-layout) |
[Setup](#setup) | [Usage](#usage) |
[How entries are produced](#how-entries-are-produced) |
[Related reading](#related-reading)

## CVE index

| CVE | Research package | CVSS |
|:----|:-----------------|:----:|
| [CVE&#8209;2026&#8209;45829](CVE-2026-45829/) | **Chroma ChromaDB (Python backend)**<br>`trust_remote_code` Code Injection (Pre-Auth) to RCE | **10.0** |
| [CVE&#8209;2025&#8209;14931](CVE-2025-14931/) | **Hugging Face smolagents**<br>Pickle Deserialization to RCE (Sandbox Escape) | **10.0** |
| [CVE&#8209;2026&#8209;28289](CVE-2026-28289/) | **FreeScout**<br>TOCTOU File Upload Bypass to RCE | **10.0** |
| [CVE&#8209;2026&#8209;28409](CVE-2026-28409/) | **WeGIA**<br>OS Command Injection to RCE<br><br>**Bypass / fix review:** symlink file read + SQL injection in patched restore | **10.0** |
| [CVE&#8209;2025&#8209;47916](CVE-2025-47916/) | **Invision Community**<br>SSTI to RCE (Pre-Auth) | **10.0** |
| [CVE&#8209;2025&#8209;53833](CVE-2025-53833/) | **LaRecipe (Laravel)**<br>SSTI to RCE | **10.0** |
| [CVE&#8209;2024&#8209;45409](CVE-2024-45409/) | **ruby-saml**<br>XML Signature Wrapping Auth Bypass | **10.0** |
| [CVE&#8209;2022&#8209;0735](CVE-2022-0735/) | **GitLab CE/EE**<br>Runner Token Info Disclosure to RCE (Authenticated, Reporter+) | **10.0** |
| [CVE&#8209;2026&#8209;44182](CVE-2026-44182/) | **Jupyter Enterprise Gateway**<br>Kubernetes Manifest Injection via Jinja2 Template Rendering<br><br>**Bypass / fix review:** fixed build still allows arbitrary kernel image + hostPath mounts by design; defense layers held | **10.0** |
| [CVE&#8209;2026&#8209;65887](CVE-2026-65887/) | **Balbooa Gridbox (Joomla)**<br>Unauthenticated Arbitrary Password Reset<br><br>**Bypass / fix review:** 2.20.2 fix leaks the reset code in the JSON response; full ATO still reachable | **10.0** |
| [CVE&#8209;2026&#8209;45336](CVE-2026-45336/) | **HireFlow**<br>Hard-coded Flask secret_key Auth Bypass<br><br>**Bypass / fix review:** v1.3 "fix" never removed the key; auth/IDOR/CSRF all fall | **10.0** |
| [CVE&#8209;2026&#8209;46339](CVE-2026-46339/) | **9router**<br>Unauthenticated RCE via Unprotected MCP Custom Plugin Routes | **10.0** |
| [CVE&#8209;2026&#8209;44181](CVE-2026-44181/) | **Jupyter Enterprise Gateway**<br>Jinja2 SSTI (RCE) | **10.0** |
| [CVE&#8209;2026&#8209;54159](CVE-2026-54159/) | **PrestaShop module `ps_facetedsearch`**<br>PrestaShop ps_facetedsearch unauthenticated PHP object injection | **10.0** |
| [CVE&#8209;2023&#8209;29509](CVE-2023-29509/) | **xwiki-platform-flamingo-theme-ui**<br>XWiki Platform Eval Injection (RCE) | **10.0** |
| [CVE&#8209;2026&#8209;30860](CVE-2026-30860/) | **WeKnora**<br>SQL Injection Bypass (ARRAY/ROW AST) to RCE | **9.9** |
| [CVE&#8209;2026&#8209;30861](CVE-2026-30861/) | **WeKnora**<br>OS Command Injection (MCP `-p` Flag Bypass) | **9.9** |
| [CVE&#8209;2026&#8209;1868](CVE-2026-1868/) | **GitLab AI Gateway**<br>SSTI to DoS/Code Execution<br><br>**Bypass / fix review:** filter abuse + `%` operator bypass patched sandbox | **9.9** |
| [CVE&#8209;2025&#8209;58159](CVE-2025-58159/) | **WeGIA**<br>File Upload to RCE | **9.9** |
| [CVE&#8209;2026&#8209;2749](CVE-2026-2749/) | **Centreon Open Tickets**<br>Path Traversal to RCE | **9.9** |
| [CVE&#8209;2025&#8209;11539](CVE-2025-11539/) | **Grafana Image Renderer**<br>Arbitrary File Write to RCE | **9.9** |
| [CVE&#8209;2016&#8209;15057](CVE-2016-15057/) | **Apache Continuum**<br>Command Injection (Pre-Auth) | **9.9** |
| [CVE&#8209;2025&#8209;12421](CVE-2025-12421/) | **Mattermost Server**<br>Token Type Confusion to Account Takeover | **9.9** |
| [CVE&#8209;2025&#8209;4981](CVE-2025-4981/) | **Mattermost Server**<br>Path Traversal to Arbitrary File Write | **9.9** |
| [CVE&#8209;2024&#8209;37288](CVE-2024-37288/) | **Kibana**<br>YAML Deserialization (`!!js/function`) to RCE | **9.9** |
| [CVE&#8209;2026&#8209;14364](CVE-2026-14364/) | **themetechmount TrueBooker (WordPress plugin)**<br>Unauthenticated Arbitrary Password Reset to Admin Account Takeover | **9.8** |
| [CVE&#8209;2025&#8209;53606](CVE-2025-53606/) | **Apache Seata (Fury)**<br>Deserialization Whitelist Bypass to RCE<br><br>**Bypass / fix review:** AllowListChecker pre-registration bypass | **9.8** |
| [CVE&#8209;2025&#8209;32897](CVE-2025-32897/) | **Apache Seata (Raft)**<br>Insecure Deserialization to RCE | **9.8** |
| [CVE&#8209;2026&#8209;3296](CVE-2026-3296/) | **WPEverest Everest Forms**<br>PHP Object Injection to RCE (Authenticated trigger, KEV-listed) | **9.8** |
| [CVE&#8209;2025&#8209;67895](CVE-2025-67895/) | **Apache Airflow Edge3**<br>Exposed Internal RPC API to RCE | **9.8** |
| [CVE&#8209;2025&#8209;48913](CVE-2025-48913/) | **Apache CXF (JMS Transport)**<br>JNDI Injection to RCE<br><br>**Bypass / fix review:** `AbstractMessageListenerContainer` bypasses `JndiHelper` fix | **9.8** |
| [CVE&#8209;2025&#8209;54466](CVE-2025-54466/) | **Apache OFBiz (Scrum Plugin)**<br>SVN Argument Injection to RCE | **9.8** |
| [CVE&#8209;2026&#8209;2635](CVE-2026-2635/) | **MLflow**<br>Default Credentials Auth Bypass<br><br>**Bypass / fix review:** FastAPI route auth bypass | **9.8** |
| [CVE&#8209;2026&#8209;23906](CVE-2026-23906/) | **Apache Druid**<br>LDAP Auth Bypass (Empty Password) | **9.8** |
| [CVE&#8209;2025&#8209;59390](CVE-2025-59390/) | **Apache Druid**<br>Kerberos Auth Bypass (Weak PRNG Cookie Signing) | **9.8** |
| [CVE&#8209;2026&#8209;28268](CVE-2026-28268/) | **Vikunja**<br>Auth Bypass via Password Reset Token Reuse | **9.8** |
| [CVE&#8209;2025&#8209;69985](CVE-2025-69985/) | **FUXA**<br>Auth Bypass to RCE<br><br>**Bypass / fix review:** JWT forgery + insecure defaults on patched | **9.8** |
| [CVE&#8209;2025&#8209;60355](CVE-2025-60355/) | **OneBlog (Java/FreeMarker)**<br>SSTI to RCE<br><br>**Bypass / fix review:** "fixed" version still exploitable | **9.8** |
| [CVE&#8209;2025&#8209;58046](CVE-2025-58046/) | **DataEase (Java/Spring Boot)**<br>JNDI Injection to RCE<br><br>**Bypass / fix review:** fix only patches Impala, CK/SQLServer unpatched | **9.8** |
| [CVE&#8209;2025&#8209;66489](CVE-2025-66489/) | **Cal.com**<br>Auth Bypass via TOTP Code Injection | **9.8** |
| [CVE&#8209;2026&#8209;28391](CVE-2026-28391/) | **OpenClaw**<br>Command Injection via cmd.exe Parsing Mismatch | **9.8** |
| [CVE&#8209;2025&#8209;29953](CVE-2025-29953/) | **Apache ActiveMQ NMS**<br>Deserialization Filter Bypass | **9.8** |
| [CVE&#8209;2025&#8209;27531](CVE-2025-27531/) | **Apache InLong Manager**<br>JDBC URL Sanitization Bypass to File Read/RCE | **9.8** |
| [CVE&#8209;2025&#8209;62515](CVE-2025-62515/) | **pyquokka FlightServer**<br>Pickle Deserialization to RCE<br><br>**Bypass / fix review:** do_get/do_put sinks bypass do_action-only fix | **9.8** |
| [CVE&#8209;2026&#8209;0773](CVE-2026-0773/) | **Upsonic**<br>Cloudpickle Deserialization to RCE | **9.8** |
| [CVE&#8209;2026&#8209;0760](CVE-2026-0760/) | **MetaGPT**<br>Pickle Deserialization + eval() to RCE | **9.8** |
| [CVE&#8209;2024&#8209;31866](CVE-2024-31866/) | **Apache Zeppelin**<br>Environment Variable Injection to RCE<br><br>**Bypass / fix review:** `ZEPPELIN_IMPERSONATE_CMD` bypasses `printf %q` fix | **9.8** |
| [CVE&#8209;2026&#8209;0769](CVE-2026-0769/) | **Langflow**<br>Eval Injection via `exec()` to RCE (0-day) | **9.8** |
| [CVE&#8209;2026&#8209;0768](CVE-2026-0768/) | **Langflow**<br>Code Injection via `exec()` to RCE<br><br>**Bypass / fix review:** `AUTO_LOGIN=true` default bypasses auth fix | **9.8** |
| [CVE&#8209;2026&#8209;0761](CVE-2026-0761/) | **MetaGPT**<br>Code Injection via `eval()` to RCE<br><br>**Bypass / fix review:** `import_class()` + `pickle.loads()` bypass eval() fix | **9.8** |
| [CVE&#8209;2025&#8209;50213](CVE-2025-50213/) | **Apache Airflow (Snowflake)**<br>SQL Injection via f-string Interpolation<br><br>**Bypass / fix review:** fix validates 2/8 parameters, 6 remain injectable | **9.8** |
| [CVE&#8209;2023&#8209;42117](CVE-2023-42117/) | **Exim MTA**<br>Improper IP Validation (PROXY Protocol) to DoS | **9.8** |
| [CVE&#8209;2026&#8209;41940](CVE-2026-41940/) | **cPanel & WHM**<br>Pre-Auth CRLF Session Injection to Auth Bypass + RCE | **9.8** |
| [CVE&#8209;2026&#8209;45538](CVE-2026-45538/) | **OpenSIPS**<br>`sip_to_json()` Stack Buffer Overflow to DoS | **9.8** |
| [CVE&#8209;2026&#8209;61808](CVE-2026-61808/) | **HKUDS LightRAG**<br>Missing Auth to Unauthenticated Read/Write/Delete | **9.8** |
| [CVE&#8209;2026&#8209;48085](CVE-2026-48085/) | **OpenReception**<br>Missing Authorization to Unauthenticated GLOBAL_ADMIN Creation | **9.8** |
| [CVE&#8209;2026&#8209;66713](CVE-2026-66713/) | **Apache Axis2/Java**<br>Unauthenticated Java Deserialization RCE via Tribes Clustering | **9.8** |
| [CVE&#8209;2021&#8209;32824](CVE-2021-32824/) | **Apache Dubbo**<br>Apache Dubbo Pre-Authentication Remote Code Execution | **9.8** |
| [CVE&#8209;2025&#8209;15467](CVE-2025-15467/) | **OpenSSL < 3.0.19**<br>CMS AEAD Stack Buffer Overflow | **9.8** |
| [CVE&#8209;2025&#8209;62507](CVE-2025-62507/) | **Redis 8.2.x (`XACKDEL`)**<br>Redis 8.2 XACKDEL Stack Overflow Lab | **9.8** |
| [CVE&#8209;2026&#8209;16258](CVE-2026-16258/) | **Ajax Search Lite**<br>Unauthenticated PHP Object Injection | **9.8** |
| [CVE&#8209;2026&#8209;41252](CVE-2026-41252/) | **xrdp**<br>Pre-Auth Remote Code Execution (Heap OOB Write) | **9.8** |
| [CVE&#8209;2026&#8209;64608](CVE-2026-64608/) | **Apache Fory (C++)**<br>Compatible-Mode Heap Type Confusion | **9.8** |
| [CVE&#8209;2024&#8209;56325](CVE-2024-56325/) | **Apache Pinot**<br>Matrix Parameter Authentication Bypass | **9.8** |
| [CVE&#8209;2026&#8209;33765](CVE-2026-33765/) | **Pi-hole AdminLTE**<br>OS Command Injection | **9.8** |
| [CVE&#8209;2026&#8209;18366](CVE-2026-18366/) | **Events Manager**<br>< 7.4.1 Unauthenticated Privilege Escalation to Administrator | **9.8** |
| [CVE&#8209;2026&#8209;19089](CVE-2026-19089/) | **Product Input Fields for WooCommerce**<br>Unauthenticated Arbitrary File Upload / RCE | **9.8** |
| [CVE&#8209;2026&#8209;16299](CVE-2026-16299/) | **Single Sign On For TNG**<br>< 2.2.0 Unauthenticated Arbitrary Password Reset | **9.8** |
| [CVE&#8209;2026&#8209;50027](CVE-2026-50027/) | **mcp-memory-service**<br>missing authentication on /api/documents/* | **9.8** |
| [CVE&#8209;2026&#8209;46670](CVE-2026-46670/) | **YesWiki `yeswiki/yeswiki`**<br>YesWiki < 4.6.4 Unauthenticated SQL Injection | **9.8** |
| [CVE&#8209;2026&#8209;66583](CVE-2026-66583/) | **Forminator**<br>WPMU DEV Forminator (WordPress plugin) — PHP Object Injection | **9.8** |
| [CVE&#8209;2026&#8209;52889](CVE-2026-52889/) | **verbb/formie**<br>Verbb Formie SSTI in Hidden field defaults | **9.8** |
| [CVE&#8209;2026&#8209;85506](CVE-2026-85506/) | **FreeIPMI `ipmi-oem` — Dell `get-system-info idrac-info` subcommand**<br>— FreeIPMI `ipmi-oem` Stack-Based Buffer Overflow | **9.8** |
| [CVE&#8209;2026&#8209;85509](CVE-2026-85509/) | **FreeIPMI client tools — `bmc-device --read-fru` (`libfreeipmi/fru/ipmi-fru.c`)**<br>— FreeIPMI `_read_fru_data` Stack-Based Buffer Overflow | **9.8** |
| [CVE&#8209;2026&#8209;56207](CVE-2026-56207/) | **impalad hs2-http SAML2 authentication (`HiveSamlAuthTokenGenerator`)**<br>— Apache Impala SAML2 Bearer-Token Authentication Bypass | **9.8** |
| [CVE&#8209;2026&#8209;14349](CVE-2026-14349/) | **TrueBooker – Appointment Booking and Scheduler System (WordPress plugin, slug `truebooker-appointment-booking`)**<br>— TrueBooker Unauthenticated Arbitrary User Email Modification | **9.8** |
| [CVE&#8209;2026&#8209;97359](CVE-2026-97359/) | **fixture**<br>HFS 2.4.0 unauthenticated RCE via multipart upload-filename template injection | **9.8** |
| [CVE&#8209;2026&#8209;12227](CVE-2026-12227/) | **Visual Composer Website Builder (WordPress plugin, `visualcomposer`)**<br>— Visual Composer Website Builder unauthenticated LFI | **9.8** |
| [CVE&#8209;2026&#8209;14281](CVE-2026-14281/) | **WordPress plugin `automation-web-platform` (Automation Web Platform – Notifications and OTP for WooCommerce, Advanced Country Code)**<br>— 101gen Automation Web Platform Unauthenticated Privilege Escalation | **9.8** |
| [CVE&#8209;2026&#8209;85751](CVE-2026-85751/) | **Mailu nginx front container (`src/front/conf/proxy.conf`) → admin SSO (`src/admin/mailu/sso/views/base.py::_proxy`)**<br>— Mailu: authentication bypass via spoofable `X-Forwarded-By` | **9.8** |
| [CVE&#8209;2026&#8209;93643](CVE-2026-93643/) | **Zimbra Collaboration Suite (ZCS) — OnlyOffice / Document Editing integration, `/downloadas/:docid` save path**<br>- Zimbra Collaboration Suite (ZCS) OnlyOffice / Document Editing | **9.8** |
| [CVE&#8209;2026&#8209;76183](CVE-2026-76183/) | **Apache Tomcat — WebSocket endpoint resolution (`WsServerContainer`) vs. servlet security-constraint matching (`RealmBase`)**<br>— Apache Tomcat WebSocket security-constraint bypass | **9.8** |
| [CVE&#8209;2026&#8209;67827](CVE-2026-67827/) | **ZLMediaKit MediaServer — HTTP API (`server/WebApi.cpp`, `server/FFmpegSource.cpp`)**<br>— ZLMediaKit setServerConfig configuration overwrite to remote code execution | **9.8** |
| [CVE&#8209;2026&#8209;96067](CVE-2026-96067/) | **PocSmith research package** | **9.8** |
| [CVE&#8209;2026&#8209;96078](CVE-2026-96078/) | **PocSmith research package** | **9.8** |
| [CVE&#8209;2026&#8209;132566](CVE-2026-132566/) | **PocSmith research package** | **9.8** |
| [CVE&#8209;2025&#8209;24490](CVE-2025-24490/) | **Mattermost Server (Boards Plugin)**<br>SQL Injection (Blind) | **9.6** |
| [CVE&#8209;2026&#8209;50540](CVE-2026-50540/) | **Kata Containers**<br>Config Path Annotation Arbitrary File Loading to Host Root Exec | **9.6** |
| [CVE&#8209;2026&#8209;73843](CVE-2026-73843/) | **OpenChoreo control-plane `cluster-gateway`**<br>OpenChoreo cluster-gateway unauthenticated data-plane management APIs | **9.6** |
| [CVE&#8209;2026&#8209;71319](CVE-2026-71319/) | **@nuxt/devtools**<br>Nuxt DevTools Unauthenticated WebSocket RPC Remote Code Execution | **9.6** |
| [CVE&#8209;2026&#8209;53649](CVE-2026-53649/) | **fixture**<br>— Joro unauthenticated cross-origin plugin upload → RCE | **9.6** |
| [CVE&#8209;2026&#8209;85185](CVE-2026-85185/) | **Canonical LXD (btrfs storage driver)**<br>— LXD btrfs subvolume-path traversal (lab package) | **9.6** |
| [CVE&#8209;2026&#8209;53488](CVE-2026-53488/) | **containerd CRI plugin**<br>Image LABEL Host Command Execution | **9.4** |
| [CVE&#8209;2026&#8209;63221](CVE-2026-63221/) | **CodeIgniter4 Query Builder `deleteBatch()`**<br>CodeIgniter4 deleteBatch() SQL Injection | **9.4** |
| [CVE&#8209;2026&#8209;50561](CVE-2026-50561/) | **xerrors Yuxi**<br>Yuxi JWT Authentication Bypass<br><br>**Bypass / fix review:** v0.6.2 fix sufficient; no bypass or sibling variant found | **9.4** |
| [CVE&#8209;2026&#8209;19478](CVE-2026-19478/) | **GitLab CE/EE GraphQL API**<br>GitLab GraphQL Multiplex Query Swap (Unauthenticated Code Injection)<br><br>**Bypass / fix review:** Disclosure basis: this analysis covers ONLY the already-patched, already-disclosed | **9.4** |
| [CVE&#8209;2026&#8209;94084](CVE-2026-94084/) | **Suricata — HTTP/2 detection engine (`rust/src/http2/detect.rs`, `SCHttp2TxGetHeader`)**<br>— Suricata HTTP/2 response-header multi-buffer use-after-free | **9.4** |
| [CVE&#8209;2026&#8209;93903](CVE-2026-93903/) | **OpenLiteSpeed / LSWS server core, `HttpReq::locationToUrl()` (`src/http/httpreq.cpp`)**<br>— LiteSpeed Web Server / OpenLiteSpeed internal-redirect path traversal | **9.4** |
| [CVE&#8209;2026&#8209;103056](CVE-2026-103056/) | **`services/actions` — CrowdStrike Real Time Response command construction**<br>— AiSOC CrowdStrike RTR command injection | **9.4** |
| [CVE&#8209;2026&#8209;55971](CVE-2026-55971/) | **Apache Thrift**<br>Pre-Auth ZLIB Heap Buffer Overflow Write | **9.3** |
| [CVE&#8209;2026&#8209;65520](CVE-2026-65520/) | **miniOrange WP OAuth Server**<br><= 6.2.0 SQL Injection | **9.3** |
| [CVE&#8209;2026&#8209;66659](CVE-2026-66659/) | **Tablesome Table**<br>Authenticated Blind SQL Injection | **9.3** |
| [CVE&#8209;2026&#8209;59683](CVE-2026-59683/) | **CalcProgrammer1 OpenRGB SDK network server (`ProfileManager`)**<br>— OpenRGB Arbitrary File Write via SDK Profile Name | **9.3** |
| [CVE&#8209;2026&#8209;88877](CVE-2026-88877/) | **Traefik Kubernetes ingress-nginx provider**<br>— Traefik ingress-nginx from-to-www-redirect Authentication Bypass | **9.3** |
| [CVE&#8209;2026&#8209;95601](CVE-2026-95601/) | **`woo-product-filter` — Product Filter by WBW (WBW Plugins), WordPress plugin**<br>Product Filter by WBW unauthenticated SQL injection | **9.3** |
| [CVE&#8209;2026&#8209;86863](CVE-2026-86863/) | **fixture**<br>— pgAdmin 4 Webserver Authentication Bypass | **9.3** |
| [CVE&#8209;2026&#8209;77621](CVE-2026-77621/) | **vectordotdev Vector — `file` sink (`src/sinks/file/mod.rs`)**<br>— Vector file sink: arbitrary file write via templated path | **9.3** |
| [CVE&#8209;2026&#8209;103041](CVE-2026-103041/) | **`lightllm/server/embed_cache/manager.py` — multimodal embed-cache RPyC service**<br>— ModelTC LightLLM: Unauthenticated RCE via the Embed Cache RPyC Service | **9.3** |
| [CVE&#8209;2026&#8209;58154](CVE-2026-58154/) | **Apache Traffic Server**<br>OOB Write in MIME/Header Parsing | **9.2** |
| [CVE&#8209;2026&#8209;66914](CVE-2026-66914/) | **SEBLOD CCK (Joomla)**<br>Unauthenticated Path Traversal to Arbitrary File Read | **9.2** |
| [CVE&#8209;2026&#8209;43631](CVE-2026-43631/) | **llama.cpp / llama-server**<br>llama.cpp llama-server Use-After-Free via sleep-idle Race | **9.2** |
| [CVE&#8209;2026&#8209;67285](CVE-2026-67285/) | **SP Page Builder extension for Joomla**<br>JoomShaper SP Page Builder Unauthenticated LFI | **9.2** |
| [CVE&#8209;2026&#8209;70460](CVE-2026-70460/) | **rsync daemon receiver**<br>rsync Path Traversal via --partial-dir/--backup-dir Symlink | **9.2** |
| [CVE&#8209;2026&#8209;53790](CVE-2026-53790/) | **rsync**<br>< 3.5.0 RSYNC_CONNECT_PROG %H Command Injection | **9.2** |
| [CVE&#8209;2026&#8209;93868](CVE-2026-93868/) | **`modules/users/inc/users.passrecover.php` (Cotonti CMF, PHP ≥ 7.3)**<br>— Cotonti CMF ≤ 1.0.0 Predictable Password Recovery Token (CWE-338) | **9.2** |
| [CVE&#8209;2026&#8209;79752](CVE-2026-79752/) | **CakePHP `cakephp/database` — `Cake\Database\FunctionsBuilder`**<br>CakePHP FunctionsBuilder SQL Injection | **9.2** |
| [CVE&#8209;2026&#8209;46495](CVE-2026-46495/) | **OpenDJ `opendj-server-legacy` — JMX RMI connector (`RmiConnector`, `RmiAuthenticator`)**<br>— OpenDJ Pre-Auth Deserialization in the JMX RMI Connector | **9.2** |
| [CVE&#8209;2026&#8209;26988](CVE-2026-26988/) | **LibreNMS**<br>SQL Injection (Blind) | **9.1** |
| [CVE&#8209;2026&#8209;28370](CVE-2026-28370/) | **OpenStack Vitrage**<br>Eval Injection to RCE | **9.1** |
| [CVE&#8209;2026&#8209;28215](CVE-2026-28215/) | **Hoppscotch**<br>Auth Bypass to Config Overwrite | **9.1** |
| [CVE&#8209;2025&#8209;55010](CVE-2025-55010/) | **Kanboard**<br>Deserialization to RCE<br><br>**Bypass / fix review:** session handler bypass | **9.1** |
| [CVE&#8209;2025&#8209;29927](CVE-2025-29927/) | **Next.js**<br>Middleware Authorization Bypass | **9.1** |
| [CVE&#8209;2025&#8209;6000](CVE-2025-6000/) | **HashiCorp Vault**<br>Audit Log Prefix Code Injection to RCE | **9.1** |
| [CVE&#8209;2025&#8209;68670](CVE-2025-68670/) | **xrdp**<br>Pre-Auth Stack Buffer Overflow (RIP Control / RCE Primitives)<br><br>**Bypass / fix review:** v0.10.5 fix misses `xrdp_sec.c` heap overflow path | **9.1** |
| [CVE&#8209;2026&#8209;59083](CVE-2026-59083/) | **Apache Tomcat**<br>RewriteValve URL-Decoding Security-Constraint Bypass | **9.1** |
| [CVE&#8209;2025&#8209;27528](CVE-2025-27528/) | **Apache InLong Manager**<br>Apache InLong Manager JDBC URL Sensitive Parameter Filter Bypass | **9.1** |
| [CVE&#8209;2026&#8209;48019](CVE-2026-48019/) | **`laravel/framework` (default `email` validation rule + Mail address layer)**<br>— Laravel Framework CRLF Injection in Default Email Rule (SMTP Smuggling) | **8.9** |
| [CVE&#8209;2026&#8209;23918](CVE-2026-23918/) | **Apache HTTP Server (mod_http2)**<br>Pre-Auth HTTP/2 Early-Reset Double Free (DoS) | **8.8** |
| [CVE&#8209;2025&#8209;66524](CVE-2025-66524/) | **Apache NiFi**<br>Unsafe Deserialization via GetAsanaObject Processor | **8.8** |
| [CVE&#8209;2026&#8209;0766](CVE-2026-0766/) | **Open WebUI**<br>exec() Code Injection to RCE | **8.8** |
| [CVE&#8209;2026&#8209;0765](CVE-2026-0765/) | **Open WebUI**<br>pip Command Injection to RCE (0-day) | **8.8** |
| [CVE&#8209;2025&#8209;49828](CVE-2025-49828/) | **CyberArk Conjur**<br>SSTI to RCE via ERB Policy Factory | **8.8** |
| [CVE&#8209;2025&#8209;53192](CVE-2025-53192/) | **Apache Commons OGNL**<br>Expression Injection to RCE | **8.8** |
| [CVE&#8209;2024&#8209;43115](CVE-2024-43115/) | **Apache DolphinScheduler**<br>Script Alert Plugin Authenticated RCE<br><br>**Bypass / fix review:** 6 bypass techniques against `.sh` extension check | **8.8** |
| [CVE&#8209;2025&#8209;27818](CVE-2025-27818/) | **Apache Kafka Connect**<br>LdapLoginModule Denylist Bypass to RCE<br><br>**Bypass / fix review:** OAuthBearer SSRF bypasses patched denylist | **8.8** |
| [CVE&#8209;2025&#8209;26866](CVE-2025-26866/) | **Apache HugeGraph PD**<br>Hessian Deserialization to RCE | **8.8** |
| [CVE&#8209;2025&#8209;15566](CVE-2025-15566/) | **ingress-nginx**<br>Nginx Config Injection to RCE | **8.8** |
| [CVE&#8209;2026&#8209;19385](CVE-2026-19385/) | **PostgreSQL `pg_dump` client utility**<br>PostgreSQL pg_dump heap buffer overflow (crafted transform list) | **8.8** |
| [CVE&#8209;2026&#8209;70456](CVE-2026-70456/) | **rsync daemon**<br>rsync read_args() Heap Out-of-Bounds Write<br><br>**Bypass / fix review:** v3.5.0 fix reviewed; no bypass or sibling variant found | **8.8** |
| [CVE&#8209;2026&#8209;70461](CVE-2026-70461/) | **RsyncProject rsync (daemon + network client, `exclude.c`)**<br>rsync < 3.5.0 — Heap Out-of-Bounds Write via files-from Entry | **8.8** |
| [CVE&#8209;2026&#8209;78424](CVE-2026-78424/) | **SUSE NeuVector — enforcer/agent sniffer ("packet capture") filter**<br>— NeuVector sniffer-filter OS command injection | **8.8** |
| [CVE&#8209;2026&#8209;122539](CVE-2026-122539/) | **PocSmith research package** | **8.8** |
| [CVE&#8209;2025&#8209;7734](CVE-2025-7734/) | **GitLab CE/EE**<br>Stored XSS via Code Navigation (Account Takeover) | **8.7** |
| [CVE&#8209;2026&#8209;10050](CVE-2026-10050/) | **Eclipse Jetty**<br>Digest Auth ISO-8859-1 Password-Collision Auth Bypass | **8.7** |
| [CVE&#8209;2026&#8209;48489](CVE-2026-48489/) | **symfony/security-http**<br>Symfony security-http: Firewall Bypass via failure_forward Subrequest | **8.7** |
| [CVE&#8209;2026&#8209;92593](CVE-2026-92593/) | **fixture**<br>— Craft CMS 5.10.0–5.10.12 Authenticated RCE (returnUrl HMAC oracle → unsandboxed Twig) | **8.7** |
| [CVE&#8209;2026&#8209;103055](CVE-2026-103055/) | **AiSOC `services/realtime` — WebSocket/SSE realtime edge**<br>— AiSOC realtime ticket authentication bypass | **8.7** |
| [CVE&#8209;2026&#8209;71979](CVE-2026-71979/) | **fixture**<br>— INDI indiserver unauthenticated stack buffer overflow | **8.7** |
| [CVE&#8209;2026&#8209;11349](CVE-2026-11349/) | **Modern Events Calendar Lite**<br>Unauthenticated Blind SQL Injection (DB Read) | **8.6** |
| [CVE&#8209;2024&#8209;21626](CVE-2024-21626/) | **runc**<br>Container Escape via Leaked FD (Host FS R/W) | **8.6** |
| [CVE&#8209;2026&#8209;47194](CVE-2026-47194/) | **Frappe Framework**<br>Host-Header Poisoning to Magic-Link Account Takeover | **8.6** |
| [CVE&#8209;2026&#8209;63637](CVE-2026-63637/) | **Dgraph**<br>Unauthenticated DQL Injection via GraphQL Regexp Filter | **8.6** |
| [CVE&#8209;2026&#8209;88926](CVE-2026-88926/) | **WordPress plugin `vikrentitems` (E4J s.r.l.)**<br>— VikRentItems Flexible Rental Management System: Unauthenticated SQL Injection | **8.6** |
| [CVE&#8209;2026&#8209;70632](CVE-2026-70632/) | **FFmpeg**<br>CFHD Decoder Heap OOB Write via Crafted AVI | **8.5** |
| [CVE&#8209;2026&#8209;64642](CVE-2026-64642/) | **Next.js**<br>Turbopack Middleware/Proxy Authentication Bypass (Single-Locale i18n) | **8.3** |
| [CVE&#8209;2026&#8209;29035](CVE-2026-29035/) | **civetweb `read_websocket()`**<br>CivetWeb WebSocket permessage-deflate Out-of-Bounds Write | **8.3** |
| [CVE&#8209;2024&#8209;56143](CVE-2024-56143/) | **Strapi**<br>IDOR via lookup Parameter Injection | **8.2** |
| [CVE&#8209;2026&#8209;53657](CVE-2026-53657/) | **`lima-guestagent`**<br>lima-vm lima Guest Agent Socket Privilege Escalation | **8.2** |
| [CVE&#8209;2026&#8209;76548](CVE-2026-76548/) | **Profile Builder (User Profile Builder) WordPress plugin, slug `profile-builder` (Cozmoslabs)**<br>Profile Builder < 4.0.1 — Unauthenticated Front-End Upload Auth Bypass | **8.2** |
| [CVE&#8209;2026&#8209;42859](CVE-2026-42859/) | **neatvnc**<br>RSA-AES Pre-Auth Stack Buffer Overflow (RIP Hijack with No Canary) | **8.1** |
| [CVE&#8209;2026&#8209;18039](CVE-2026-18039/) | **Essential Addons for Elementor**<br>< 6.7.2 Unauthenticated Privilege Escalation | **8.1** |
| [CVE&#8209;2026&#8209;82842](CVE-2026-82842/) | **WordPress plugin `miniorange-saml-20-single-sign-on` (SAML Single Sign On – SSO Login)**<br>— miniOrange SAML Single Sign On — Unauthenticated Privilege Escalation via Account Matching | **8.1** |
| [CVE&#8209;2026&#8209;19125](CVE-2026-19125/) | **EthPress – Web3 Login (`ethpress`) WordPress plugin**<br>EthPress (Web3 Login) unauthenticated authentication bypass | **8.1** |
| [CVE&#8209;2026&#8209;73636](CVE-2026-73636/) | **fixture**<br>- Apache HTTP Server `mod_auth_digest` one-time-nonce replay | **8.1** |
| [CVE&#8209;2026&#8209;61548](CVE-2026-61548/) | **fixture**<br>Lab: rsyslog 8.2604.0 with mmpstrucdata | **8.1** |
| [CVE&#8209;2025&#8209;10622](CVE-2025-10622/) | **Foreman (Red Hat Satellite)**<br>OS Command Injection | **8.0** |
| [CVE&#8209;2026&#8209;41702](CVE-2026-41702/) | **VMware Fusion 25.x**<br>TOCTOU LPE via cnx-tmp Symlink Race (chown arbitrary file ownership) | **7.8** |
| [CVE&#8209;2026&#8209;24289](CVE-2026-24289/) | **Windows Kernel (ntoskrnl.exe)**<br>IOCP Race Condition Use-After-Free (LPE) | **7.8** |
| [CVE&#8209;2026&#8209;19624](CVE-2026-19624/) | **NetworkManager-l2tp VPN plugin (`nm-l2tp-service`, root daemon)**<br>— NetworkManager-l2tp vpn.data Newline Injection → Root Code Execution | **7.8** |
| [CVE&#8209;2026&#8209;122711](CVE-2026-122711/) | **PocSmith research package** | **7.8** |
| [CVE&#8209;2026&#8209;125494](CVE-2026-125494/) | **PocSmith research package** | **7.8** |
| [CVE&#8209;2026&#8209;62242](CVE-2026-62242/) | **Spring Boot Admin**<br>Unauthenticated SSRF with Response Exfiltration | **7.7** |
| [CVE&#8209;2026&#8209;91947](CVE-2026-91947/) | **FreeRDP server core, dynamic virtual channel (DRDYNVC) parser (`server.c`)**<br>— FreeRDP server DRDYNVC use-after-free | **7.7** |
| [CVE&#8209;2026&#8209;25506](CVE-2026-25506/) | **MUNGE `munged` authentication daemon (`src/libcommon/m_msg.c`)**<br>— MUNGE munged address-length buffer overflow | **7.7** |
| [CVE&#8209;2026&#8209;95522](CVE-2026-95522/) | **Easy Digital Downloads (WordPress plugin, slug `easy-digital-downloads`)**<br>Easy Digital Downloads (WordPress plugin) authenticated SQL injection | **7.6** |
| [CVE&#8209;2026&#8209;20348](CVE-2026-20348/) | **ClamAV libclamav XAR parser**<br>ClamAV XAR File Format Processing Memory Corruption (DoS) | **7.5** |
| [CVE&#8209;2026&#8209;26321](CVE-2026-26321/) | **OpenClaw**<br>Path Traversal / SSRF | **7.5** |
| [CVE&#8209;2026&#8209;18442](CVE-2026-18442/) | **WordPress plugin `wc-multivendor-marketplace` (WCFM Marketplace – Multivendor Marketplace for WooCommerce)**<br>— WCFM Marketplace for WooCommerce — Unauthenticated SQL Injection | **7.5** |
| [CVE&#8209;2026&#8209;45698](CVE-2026-45698/) | **fixture**<br>— Netatalk afpd stack buffer overflow in deletedir()/copydir() | **7.5** |
| [CVE&#8209;2026&#8209;45103](CVE-2026-45103/) | **OpenSIPS — `net/proto_tcp/tcp_common.h` (`tcp_parse_headers`)**<br>— OpenSIPS SIP message smuggling via TCP Content-Length integer overflow | **7.5** |
| [CVE&#8209;2026&#8209;28372](CVE-2026-28372/) | **GNU telnetd + util-linux**<br>Privilege Escalation | **7.4** |
| [CVE&#8209;2026&#8209;2580](CVE-2026-2580/) | **WP Maps (wp-google-map-plugin)**<br>Broken Access Control + Stored XSS (Unauthenticated) | **7.3** |
| [CVE&#8209;2026&#8209;49989](CVE-2026-49989/) | **`io.crate.protocols.http.HttpBlobHandler`**<br>CrateDB `_blobs` HTTP handler authorization bypass | **7.1** |
| [CVE&#8209;2026&#8209;96651](CVE-2026-96651/) | **Plex Media Server — `/system/agents/media/get` (`agentservice.media_get`)**<br>— Plex Media Server path traversal | **7.1** |
| [CVE&#8209;2026&#8209;92692](CVE-2026-92692/) | **Sulu CMS `sulu/sulu` — Smart Content `QueryBuilder`**<br>Sulu CMS unauthenticated JCR-SQL2 injection via `?categories=` | **6.9** |
| [CVE&#8209;2026&#8209;4105](CVE-2026-4105/) | **systemd (systemd-machined)**<br>Local Privilege Escalation (Improper Machine Class Access Control)<br><br>**Bypass / fix review:** class=container + Varlink vl_method_open() missing namespace check | **6.7** |
| [CVE&#8209;2025&#8209;2753](CVE-2025-2753/) | **Assimp (LWS Importer)**<br>Uninitialized Pointer Array (OOB Read / DoS) (0-day)<br><br>**Bypass / fix review:** recommended fix bypassed via 2 NULL deref paths | **6.3** |
| [CVE&#8209;2026&#8209;34980](CVE-2026-34980/) | **OpenPrinting CUPS**<br>PostScript PPD Injection to Code Execution as `lp` | **6.1** |
| [CVE&#8209;2026&#8209;18335](CVE-2026-18335/) | **Kirki – Freeform Page Builder, Website Builder & Customizer (WordPress plugin)**<br>— Kirki (WordPress plugin) Unauthenticated Blind SSRF | **5.4** |
| [CVE&#8209;2026&#8209;28417](CVE-2026-28417/) | **Vim (netrw plugin)**<br>OS Command Injection | **4.4** |
| [CVE&#8209;2026&#8209;28296](CVE-2026-28296/) | **GVFS FTP Backend**<br>CRLF Command Injection<br><br>**Bypass / fix review:** server-supplied path injection | **4.3** |
| [CVE&#8209;2026&#8209;35414](CVE-2026-35414/) | **OpenSSH**<br>Certificate Principal Matching Authentication Bypass | **N/A** |
| [CVE&#8209;2025&#8209;59060](CVE-2025-59060/) | **Apache Ranger**<br>Apache Ranger TLS Hostname Verification Bypass | **N/A** |
| [CVE&#8209;2026&#8209;94663](CVE-2026-94663/) | **ProfileGrid 6.0.0.2 Subscriber blind SQLi** | **N/A** |
| [CVE&#8209;2026&#8209;32070](CVE-2026-32070/) | **Windows Common Log File System Driver Elevation of Privilege Vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;105839](CVE-2026-105839/) | **reproduction package** | **N/A** |
| [CVE&#8209;2026&#8209;41567](CVE-2026-41567/) | **reproduction package** | **N/A** |
| [CVE&#8209;2024&#8209;25621](CVE-2024-25621/) | **reproduction package — containerd world-searchable state directory** | **N/A** |
| [CVE&#8209;2026&#8209;94440](CVE-2026-94440/) | **QA-fix** | **N/A** |
| [CVE&#8209;2026&#8209;100178](CVE-2026-100178/) | **WPAdverts &lt;= 2.3.4 unauthenticated stored XSS** | **N/A** |
| [CVE&#8209;2026&#8209;11801](CVE-2026-11801/) | **WPAdverts 2.3.2, unauthenticated configuration disclosure via \`classifieds-types\` REST route** | **N/A** |
| [CVE&#8209;2026&#8209;101160](CVE-2026-101160/) | **reproduction package — WP Ultimate Review 2.4.3 unauthenticated DoS** | **N/A** |
| [CVE&#8209;2026&#8209;103242](CVE-2026-103242/) | **reproduction package** | **N/A** |
| [CVE&#8209;2025&#8209;9951](CVE-2025-9951/) | **FFmpeg \`jpeg2000dec\` heap OOB write via crafted \`cdef\` box** | **N/A** |
| [CVE&#8209;2025&#8209;32463](CVE-2025-32463/) | **sudo-logic-package-32463-r3-20261011 — portable reproduction** | **N/A** |
| [CVE&#8209;2026&#8209;105837](CVE-2026-105837/) | **reproduction package** | **N/A** |
| [CVE&#8209;2026&#8209;92174](CVE-2026-92174/) | **reproduction package** | **N/A** |
| [CVE&#8209;2026&#8209;16742](CVE-2026-16742/) | **systemd-homed authenticate path, local privilege escalation** | **N/A** |
| [CVE&#8209;2026&#8209;98365](CVE-2026-98365/) | **reproduction package** | **N/A** |
| [CVE&#8209;2026&#8209;32181](CVE-2026-32181/) | **Connected User Experiences and Telemetry Service Denial of Service Vulnerability** | **N/A** |
| [CVE&#8209;2021&#8209;43798](CVE-2021-43798/) | **Grafana Plugin Path Traversal Allowing Local File Read** | **N/A** |
| [CVE&#8209;2026&#8209;89302](CVE-2026-89302/) | **Post Voting System &lt;= 1.0 - Unauthenticated SQLi via 'id' Parameter** | **N/A** |
| [CVE&#8209;2026&#8209;55573](CVE-2026-55573/) | **e107: Unsafe deserialization in install.php allows unauthenticated RCE via POP chain** | **N/A** |
| [CVE&#8209;2026&#8209;10595](CVE-2026-10595/) | **Path Traversal Vulnerability in parisneo/lollms** | **N/A** |
| [CVE&#8209;2026&#8209;111687](CVE-2026-111687/) | **WeRSS (we-mp-rss) through 1.5.3 RCE via template Parameter in /rss Endpoint** | **N/A** |
| [CVE&#8209;2026&#8209;27909](CVE-2026-27909/) | **PocSmith research package** | **N/A** |
| [CVE&#8209;2026&#8209;111406](CVE-2026-111406/) | **WordPress MapSVG plugin &lt;= 8.16.1 - Arbitrary File Upload vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;110887](CVE-2026-110887/) | **WordPress HivePress plugin &lt;= 1.7.32 - Remote Code Execution (RCE) vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;112005](CVE-2026-112005/) | **WhoDB 0.104.0 before 0.135.0 Arbitrary File Read/Write via DuckDB Query Editor** | **N/A** |
| [CVE&#8209;2026&#8209;112292](CVE-2026-112292/) | **CheckCle through 1.6.0 Missing Authorization via Empty PocketBase API Rules** | **N/A** |
| [CVE&#8209;2026&#8209;88900](CVE-2026-88900/) | **Apache Camel: Camel-JGroups: Unsafe Java Deserialization of Cluster Messages in the JGroups Consumer Can Lead to Remote Code Execution** | **N/A** |
| [CVE&#8209;2026&#8209;112296](CVE-2026-112296/) | **FlyCms through commit edfdf724 Default Super Administrator Credentials** | **N/A** |
| [CVE&#8209;2026&#8209;114053](CVE-2026-114053/) | **vLLM 0.7.3 before 0.31.0 RCE via mm\_processor\_kwargs.code\_revision** | **N/A** |
| [CVE&#8209;2026&#8209;111832](CVE-2026-111832/) | **WordPress WP Mailster plugin &lt;= 1.9.1.0 - Arbitrary File Upload vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;100219](CVE-2026-100219/) | **PocSmith research package** | **N/A** |
| [CVE&#8209;2026&#8209;116199](CVE-2026-116199/) | **Snipe-IT before 8.6.3 Authentication Bypass via Google SSO Callback** | **N/A** |
| [CVE&#8209;2026&#8209;114278](CVE-2026-114278/) | **Unauthenticated Command Injection via kubeconfig Username in che-machine-exec** | **N/A** |
| [CVE&#8209;2026&#8209;105016](CVE-2026-105016/) | **PocSmith research package** | **N/A** |
| [CVE&#8209;2026&#8209;61645](CVE-2026-61645/) | **Docat has Arbitrary File Upload exists in Upload API** | **N/A** |
| [CVE&#8209;2026&#8209;119597](CVE-2026-119597/) | **OpenDeepWiki through 2.0.6 Hard-coded JWT Signing Key Admin Token Forgery** | **N/A** |
| [CVE&#8209;2026&#8209;119568](CVE-2026-119568/) | **vsftpd through 3.0.5 require\_ssl\_reuse Bypass via FTPS Data Channel Hijacking** | **N/A** |
| [CVE&#8209;2026&#8209;119419](CVE-2026-119419/) | **CakePHP through 5.4.3 SQL Injection via StringExpression and IdentifierExpression Collation** | **N/A** |
| [CVE&#8209;2026&#8209;116512](CVE-2026-116512/) | **Project Manager &lt;= 4.1.1 - Unauthenticated Remote Code Execution via 'id' Parameter Function Injection** | **N/A** |
| [CVE&#8209;2026&#8209;109220](CVE-2026-109220/) | **PDF Invoice for WooCommerce + Drag and Drop Template Builder &lt;= 7.1.1 - Unauthenticated PHP Object Injection to Remote Code Execution via 'c** | **N/A** |
| [CVE&#8209;2026&#8209;103898](CVE-2026-103898/) | **Wp Social Login and Register Social Counter &lt;= 3.2.2 - Unauthenticated Authentication Bypass via Insufficient Email Verification in Social L** | **N/A** |
| [CVE&#8209;2026&#8209;118627](CVE-2026-118627/) | **MLflow SHAP load\_explainer Deserialization of Untrusted Data Remote Code Execution Vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;63393](CVE-2026-63393/) | **OpenSearch SQL plugin: Unsafe cursor deserialization permits server code execution** | **N/A** |
| [CVE&#8209;2026&#8209;119075](CVE-2026-119075/) | **Registration Form for WooCommerce &lt;= 1.1.4 - Unauthenticated Privilege Escalation to 'user\_roles' Parameter at Checkout** | **N/A** |
| [CVE&#8209;2026&#8209;104014](CVE-2026-104014/) | **Naimur Email OTP Verification for WooCommerce &lt;= 2.1.0 - Unauthenticated Authentication Bypass to Account Takeover via Abandoned Password Re** | **N/A** |
| [CVE&#8209;2026&#8209;87112](CVE-2026-87112/) | **QA Assistants &lt;= 5.3.0 - Unauthenticated PHP Object Injection to Remote Code Execution via 'raw\_name' and 'dlevent\_ver' Parameters** | **N/A** |
| [CVE&#8209;2026&#8209;95870](CVE-2026-95870/) | **wpForo Forum &lt;= 3.2.1 - Unauthenticated SQL Injection via 'data' Parameter** | **N/A** |
| [CVE&#8209;2026&#8209;120984](CVE-2026-120984/) | **Keycloak-services: keycloak-services: manage-clients to arbitrary code execution through inline javascript policy import** | **N/A** |
| [CVE&#8209;2026&#8209;120839](CVE-2026-120839/) | **WordPress WpTravelly plugin &lt;= 2.3.8 - Local File Inclusion vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;123550](CVE-2026-123550/) | **OpenAM before 16.1.4 SAML Authentication Bypass via Unsigned Assertions** | **N/A** |
| [CVE&#8209;2026&#8209;123549](CVE-2026-123549/) | **OpenAM before 16.1.4 Privilege Escalation via Self-Registration Attribute Bypass** | **N/A** |
| [CVE&#8209;2026&#8209;123551](CVE-2026-123551/) | **OpenAM 14.0.0 before 16.1.4 Session Token Disclosure via Notification WebSocket** | **N/A** |
| [CVE&#8209;2026&#8209;123522](CVE-2026-123522/) | **Vikunja before 2.7.1 Task Information Disclosure via Kanban Bucket Move Webhook** | **N/A** |
| [CVE&#8209;2026&#8209;123614](CVE-2026-123614/) | **imgproxy 4.0.0 before 4.0.16 Heap Buffer Overflow via ICO Loader Integer Overflow** | **N/A** |
| [CVE&#8209;2026&#8209;119759](CVE-2026-119759/) | **TrailBase 0.28.2 &lt; 0.35.10 IDOR via Record API File Column** | **N/A** |
| [CVE&#8209;2026&#8209;102643](CVE-2026-102643/) | **AsyncSSH: SFTPServer Chroot Escape** | **N/A** |
| [CVE&#8209;2026&#8209;123815](CVE-2026-123815/) | **pyLoad: Tar extraction creates device nodes and FIFOs (member types not filtered; tarfile extractall without filter=)** | **N/A** |
| [CVE&#8209;2026&#8209;123816](CVE-2026-123816/) | **pyLoad: Authentication bypass in API key validation (check\_apikey cache)** | **N/A** |
| [CVE&#8209;2026&#8209;84410](CVE-2026-84410/) | **apport: Local privilege escalation to root via ldd execution on an attacker-controlled ExecutablePath in automatic crash report processing** | **N/A** |
| [CVE&#8209;2026&#8209;129167](CVE-2026-129167/) | **SeaDoc converter 2.0.4 before 2.0.11 and 3.0.0 before 3.0.8 Path Traversal RCE via confluence-to-wiki** | **N/A** |
| [CVE&#8209;2026&#8209;129171](CVE-2026-129171/) | **NginxPulse 1.5.0 before 1.6.26 SQL Injection via /api/stats/:type** | **N/A** |
| [CVE&#8209;2026&#8209;63644](CVE-2026-63644/) | **bird-lg-go: Improper Neutralization of Argument Delimiters in a Command ('Argument Injection') and Exposure of Sensitive Information to an U** | **N/A** |
| [CVE&#8209;2026&#8209;129161](CVE-2026-129161/) | **Dromara free-fs 2.0.1 through 2.3.1 Password Reset Code Brute-Force Account Takeover** | **N/A** |
| [CVE&#8209;2026&#8209;100386](CVE-2026-100386/) | **Ultra Addons for Contact Form 7 &lt;= 3.5.54 - Unauthenticated Arbitrary File Read via CF7 Field Value in mPDF WriteHTML SVG Parser** | **N/A** |
| [CVE&#8209;2026&#8209;129433](CVE-2026-129433/) | **Dokploy before 0.31.1 OS Command Injection via Compose Backup serviceName** | **N/A** |
| [CVE&#8209;2026&#8209;19907](CVE-2026-19907/) | **Shipo 1.6 - 1.8.0 - Authentication Bypass to Administrator** | **N/A** |
| [CVE&#8209;2026&#8209;129483](CVE-2026-129483/) | **Cyrus SASL through 2.1.28 SRP Authentication Bypass via plugins/srp.c** | **N/A** |
| [CVE&#8209;2026&#8209;19793](CVE-2026-19793/) | **WP Import Export Lite &lt;= 3.9.32 - Unauthenticated Stored Code Execution via Placeholder Substitution in Imported Comment Content** | **N/A** |
| [CVE&#8209;2026&#8209;54039](CVE-2026-54039/) | **LibreChat: Pre-registration account takeover via attacker-controlled \`provider\` field and social-login email fallback** | **N/A** |
| [CVE&#8209;2026&#8209;134052](CVE-2026-134052/) | **Open Robotics RViz fillIndexBuffer Heap-based Buffer Overflow Remote Code Execution Vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;134172](CVE-2026-134172/) | **audio-separator before 0.47.2 RCE via Unsafe Pickle Deserialization of Demucs Models** | **N/A** |
| [CVE&#8209;2026&#8209;134694](CVE-2026-134694/) | **Gammapy through 2.1 Code Injection via WCSSHAPE FITS Header Card** | **N/A** |
| [CVE&#8209;2026&#8209;134253](CVE-2026-134253/) | **Grav API Plugin 1.0.0 before 1.1.4 RCE via blueprint-upload Theme Template Write** | **N/A** |
| [CVE&#8209;2026&#8209;134167](CVE-2026-134167/) | **devpi-web before 5.2.0 Unauthenticated Path Traversal via +doc Route** | **N/A** |
| [CVE&#8209;2026&#8209;134282](CVE-2026-134282/) | **Vikunja 0.14.0 before 2.8.0 Arbitrary File Read and Privilege Escalation via XML Binding** | **N/A** |
| [CVE&#8209;2026&#8209;134249](CVE-2026-134249/) | **SiYuan before 3.8.10 Authentication Bypass via X-Forwarded-For on History Route** | **N/A** |
| [CVE&#8209;2026&#8209;134679](CVE-2026-134679/) | **WeddingShare through 1.8.2 Missing Authorization via MediaViewer GalleryItem** | **N/A** |
| [CVE&#8209;2026&#8209;134254](CVE-2026-134254/) | **Admidio 5.0.0 before 5.0.18 Path Traversal via Documents &amp; Files Rename** | **N/A** |
| [CVE&#8209;2026&#8209;134245](CVE-2026-134245/) | **SiYuan 3.8.0 before 3.8.10 Incorrect Authorization via /assets Cross-document Asset Collision** | **N/A** |
| [CVE&#8209;2026&#8209;134704](CVE-2026-134704/) | **OpenShot Video Editor through 4.1.1 Deserialization via Legacy Project Import** | **N/A** |
| [CVE&#8209;2026&#8209;134804](CVE-2026-134804/) | **Portainer 2.39.0 before 2.39.9, 2.40.0 before 2.45.4, and 3.0.0 before 3.1.0 Authorization Bypass via WebSocket Attach and Exec** | **N/A** |
| [CVE&#8209;2026&#8209;134817](CVE-2026-134817/) | **mcp-server-kubernetes before 4.2.0 Argument Injection via Flag-Shaped Positional Operands** | **N/A** |
| [CVE&#8209;2026&#8209;134810](CVE-2026-134810/) | **diaspora\* before 0.10.0 Path Traversal via Account Import Photos Archive** | **N/A** |
| [CVE&#8209;2024&#8209;1086](CVE-2024-1086/) | **Use-after-free in Linux kernel's netfilter: nf\_tables component** | **N/A** |
| [CVE&#8209;2026&#8209;34040](CVE-2026-34040/) | **Moby: AuthZ plugin bypass with oversized request body** | **N/A** |
| [CVE&#8209;2024&#8209;2961](CVE-2024-2961/) | **GNU C Library iconv() Function Vulnerability** | **N/A** |
| [CVE&#8209;2024&#8209;6387](CVE-2024-6387/) | **Openssh: regresshion - race condition in ssh allows rce/dos** | **N/A** |
| [CVE&#8209;2026&#8209;135695](CVE-2026-135695/) | **rConfig Core 8.0.0 before 8.2.13 and Pro before 8.4.0 Authorization Bypass via Users API** | **N/A** |
| [CVE&#8209;2026&#8209;135696](CVE-2026-135696/) | **rConfig Core 8.2.19 before 8.2.22 SSRF via DeviceIpIsValid Hostname Loopback Bypass** | **N/A** |
| [CVE&#8209;2026&#8209;135691](CVE-2026-135691/) | **Open5GS WebUI through 2.8.0 Privilege Escalation via /api/db/Account** | **N/A** |
| [CVE&#8209;2026&#8209;135692](CVE-2026-135692/) | **rConfig Core 8.0.0 before 8.2.17 and Pro before 8.4.0 PHP Object Injection RCE** | **N/A** |
| [CVE&#8209;2026&#8209;135202](CVE-2026-135202/) | **WP connect Plugins (Various Versions - Unauthenticated Remote Code Execution via Backdoored Software** | **N/A** |
| [CVE&#8209;2026&#8209;135686](CVE-2026-135686/) | **Trilium through 0.107.0 SQL Injection via Sync Update Entity Name** | **N/A** |
| [CVE&#8209;2026&#8209;129968](CVE-2026-129968/) | **Template Injection in LiteSpeed Cache Plugin for Prestashop** | **N/A** |
| [CVE&#8209;2026&#8209;78114](CVE-2026-78114/) | **Apache JSPWiki: Session fixation in the login flow** | **N/A** |
| [CVE&#8209;2026&#8209;134326](CVE-2026-134326/) | **Webmin through 2.670 GnuPG Signature Check Bypass in Module Updates** | **N/A** |
| [CVE&#8209;2026&#8209;134034](CVE-2026-134034/) | **HortusFox: Identifier-position SQL Injection in HortusFox AdminController allows persistent passwordless admin access** | **N/A** |
| [CVE&#8209;2026&#8209;77230](CVE-2026-77230/) | **Camunda 8 Insecure Deserialization via Web Session Storage** | **N/A** |
| [CVE&#8209;2026&#8209;55372](CVE-2026-55372/) | **NukeViet CMS: Pre-authentication SSRF via X-Forwarded-Host in NukeViet** | **N/A** |
| [CVE&#8209;2026&#8209;136113](CVE-2026-136113/) | **WordPress Hello Clever Gateway for WooCommerce plugin &lt;= 1.8.4 - SQL Injection vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;138028](CVE-2026-138028/) | **Bagel before 2.5.5 Argument Injection via rsync Pipeline Task Options** | **N/A** |
| [CVE&#8209;2026&#8209;137995](CVE-2026-137995/) | **FOG Project before 1.6.0.119 Credential Disclosure via status/hostgetkey.php Token Endpoint** | **N/A** |
| [CVE&#8209;2026&#8209;138031](CVE-2026-138031/) | **Typebot from 2.14.0 before 3.19.0 Cross-Workspace Webhook Disclosure via Unscoped webhookId** | **N/A** |
| [CVE&#8209;2026&#8209;138121](CVE-2026-138121/) | **Kestra 1.3.24 before 1.3.41 Insufficient Credential Expiration via Basic-Auth Token Cache** | **N/A** |
| [CVE&#8209;2026&#8209;138034](CVE-2026-138034/) | **bigcommerce-api-mcp before 1.0.1 Missing Authentication via SSE Transport Routes** | **N/A** |
| [CVE&#8209;2026&#8209;116032](CVE-2026-116032/) | **Apache Perl: Stack buffer overflow in Apache2::Module::loaded()** | **N/A** |
| [CVE&#8209;2026&#8209;137702](CVE-2026-137702/) | **Exim SMTP Expansion Code Heap Out-of-Bounds Write** | **N/A** |
| [CVE&#8209;2026&#8209;137478](CVE-2026-137478/) | **Traefik before 2.11.62 ForwardAuth NTLM Authentication Bypass via Proxy-Authorization** | **N/A** |
| [CVE&#8209;2026&#8209;137186](CVE-2026-137186/) | **pluggedin-app: OS command injection via MCP server args** | **N/A** |
| [CVE&#8209;2026&#8209;139990](CVE-2026-139990/) | **GLPI 11.0.0 before 11.0.9 Unauthenticated SQL Injection via planning.php** | **N/A** |
| [CVE&#8209;2026&#8209;145814](CVE-2026-145814/) | **MeterSphere 3.6.4-lts through 3.6.10-lts Authentication Bypass via ApiKeyHandler.getUser** | **N/A** |
| [CVE&#8209;2026&#8209;145669](CVE-2026-145669/) | **JeecgBoot before 3.9.6 Missing Authorization via Online Form /online/api Endpoints** | **N/A** |
| [CVE&#8209;2026&#8209;145810](CVE-2026-145810/) | **NebulaGraph through 3.8.0 Missing Authentication in metad User Management RPCs** | **N/A** |
| [CVE&#8209;2026&#8209;145803](CVE-2026-145803/) | **ACF Frontend Admin 3.30.2 before 3.30.6 Privilege Escalation via New User Form** | **N/A** |
| [CVE&#8209;2026&#8209;137567](CVE-2026-137567/) | **llama.cpp b11450 before b12658 Out-of-Bounds Write via RPC copy\_tensor** | **N/A** |
| [CVE&#8209;2026&#8209;143151](CVE-2026-143151/) | **tcp: fix authentication bypass via unsupported TCP auth options** | **N/A** |
| [CVE&#8209;2026&#8209;130724](CVE-2026-130724/) | **NocoDB before 2026.08.0 SSRF via Integration Remote Fetch Operation** | **N/A** |
| [CVE&#8209;2026&#8209;66897](CVE-2026-66897/) | **Instance template path traversal allows arbitrary host file write as root** | **N/A** |
| [CVE&#8209;2026&#8209;53612](CVE-2026-53612/) | **util-linux mount hook\_owner TOCTOU allows local privilege escalation** | **N/A** |
| [CVE&#8209;2026&#8209;136156](CVE-2026-136156/) | **Valkey: Integer truncation in cluster publish message construction causes a heap buffer overflow** | **N/A** |
| [CVE&#8209;2026&#8209;89791](CVE-2026-89791/) | **perf: Fix use-after-free when perf mmap() revival races with the last munmap()** | **N/A** |
| [CVE&#8209;2026&#8209;14891](CVE-2026-14891/) | **Nomad vulnerable to sandbox escape in Docker task driver** | **N/A** |
| [CVE&#8209;2026&#8209;115576](CVE-2026-115576/) | **NetBird: Local Privilege Escalation via Unauthenticated IPC Socket** | **N/A** |
| [CVE&#8209;2026&#8209;119101](CVE-2026-119101/) | **Runc: github.com/opencontainers/runc: runc: criu external mount key delimiter injection via symlink allows host path bind-mount on restore** | **N/A** |
| [CVE&#8209;2026&#8209;137898](CVE-2026-137898/) | **Pam: linux-pam pam\_econf local privilege escalation via relative "(null)" config directory from empty vendor directory handling** | **N/A** |
| [CVE&#8209;2026&#8209;98116](CVE-2026-98116/) | **ALSA: pcm: Serialize PCM mmap with buffer reallocation to fix page UAF** | **N/A** |
| [CVE&#8209;2026&#8209;141382](CVE-2026-141382/) | **Exim SMTP Heap Out-of-Bounds Write in Expansion Code Running as Root** | **N/A** |
| [CVE&#8209;2026&#8209;129126](CVE-2026-129126/) | **C-Kermit before 11.1.515 Heap Buffer Overflow via putsrv() Packet Decoding** | **N/A** |
| [CVE&#8209;2026&#8209;136240](CVE-2026-136240/) | **PDF Invoice for WooCommerce + Drag and Drop Template Builder &lt;= 7.2.0 - Unauthenticated PHP Object Injection to Arbitrary File Deletion via ** | **N/A** |
| [CVE&#8209;2026&#8209;137553](CVE-2026-137553/) | **Frappe before 15.120.0 and 16.x before 16.33.0 Blind SQL Injection via X-Frappe-Request-Id Header** | **N/A** |
| [CVE&#8209;2026&#8209;110761](CVE-2026-110761/) | **ILIAS before 9.24, 10.12, and 11.5 PHP Object Injection via Test Results Import** | **N/A** |
| [CVE&#8209;2026&#8209;144942](CVE-2026-144942/) | **PDF for Ninja Forms + Drag and Drop Template Builder &lt;= 7.2.0 - Unauthenticated Deserialization of Untrusted Data to Arbitrary File Deletion** | **N/A** |
| [CVE&#8209;2023&#8209;32233](CVE-2023-32233/) | **Linux Kernel Use After Free** | **N/A** |
| [CVE&#8209;2026&#8209;30971](CVE-2026-30971/) | **ZoneMinder: Authenticated RCE via command injection in monitor Device Path** | **N/A** |
| [CVE&#8209;2026&#8209;69886](CVE-2026-69886/) | **PocSmith research package** | **N/A** |
| [CVE&#8209;2026&#8209;145205](CVE-2026-145205/) | **PDF for Contact Form 7 + Drag and Drop Template Builder &lt;= 7.2.0 - Unauthenticated Deserialization of Untrusted Data via Contact Form 7 Fiel** | **N/A** |
| [CVE&#8209;2026&#8209;137941](CVE-2026-137941/) | **Gimp: gimp: heap out-of-bounds write via unvalidated levels channel property** | **N/A** |
| [CVE&#8209;2026&#8209;149414](CVE-2026-149414/) | **n8n before 2.49.2 Expression Sandbox Escape RCE via V8 Isolate** | **N/A** |
| [CVE&#8209;2026&#8209;150960](CVE-2026-150960/) | **WordPress WP Directory Kit plugin &lt; 1.6.8 - SQL Injection vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;150559](CVE-2026-150559/) | **WordPress Master Addons for Elementor plugin &lt; 3.2.9 - Arbitrary File Upload vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;97881](CVE-2026-97881/) | **Apache TomEE: Path traversal in embedded HTTP server static resource handling** | **N/A** |
| [CVE&#8209;2026&#8209;154146](CVE-2026-154146/) | **HestiaCP domain.sh add\_web\_config os command injection** | **N/A** |
| [CVE&#8209;2026&#8209;154389](CVE-2026-154389/) | **nopCommerce 4.70.0 through 5.00.2 Privilege Escalation via Customer Excel Import** | **N/A** |
| [CVE&#8209;2026&#8209;150547](CVE-2026-150547/) | **Apache Traffic Server: mp4 plugin overflows or over-reads a stack buffer when rewriting a long query** | **N/A** |
| [CVE&#8209;2026&#8209;155682](CVE-2026-155682/) | **Nextcloud Server before 33.0.11, 34.0.6, and 35.0.3 Two-Factor Authentication Bypass via NUL Byte** | **N/A** |
| [CVE&#8209;2026&#8209;145201](CVE-2026-145201/) | **VikAppointments Services Booking Calendar &lt;= 1.2.24 - Unauthenticated Arbitrary File Upload to Remote Code Execution via 'media.dropupload' ** | **N/A** |
| [CVE&#8209;2026&#8209;155599](CVE-2026-155599/) | **VoidAuth through 1.19.4 TOTP MFA Bypass via Password-Reset Passkey Enrollment** | **N/A** |
| [CVE&#8209;2026&#8209;144039](CVE-2026-144039/) | **WordPress WPO365 plugin &lt;= 45.5 - Privilege Escalation vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;155382](CVE-2026-155382/) | **Tapflow: Unauthenticated path traversal in the relay's static file handler exposes the JWT secret and database** | **N/A** |
| [CVE&#8209;2026&#8209;156008](CVE-2026-156008/) | **Dolibarr ERP CRM through 24.0.4 Code Injection via Website Page Head-Section Split** | **N/A** |
| [CVE&#8209;2026&#8209;156009](CVE-2026-156009/) | **Dolibarr ERP CRM through 24.0.4 Missing Authorization via WebDAV ECM Directory** | **N/A** |
| [CVE&#8209;2026&#8209;122883](CVE-2026-122883/) | **PocSmith research package** | **N/A** |
| [CVE&#8209;2026&#8209;57572](CVE-2026-57572/) | **Crawl4AI: Unauthenticated RCE via Chromium launch-argument injection in browser\_config.extra\_args** | **N/A** |
| [CVE&#8209;2026&#8209;33497](CVE-2026-33497/) | **Langflow: /profile\_pictures/{folder\_name}/{file\_name} endpoint file reading** | **N/A** |
| [CVE&#8209;2026&#8209;91974](CVE-2026-91974/) | **Xen Orchestra before 0.53.0 Unauthenticated RCE via /api/updater WebSocket** | **N/A** |
| [CVE&#8209;2026&#8209;125930](CVE-2026-125930/) | **Quay: red hat quay: scoped credentials gain full account rights over /v1 through a signed grant** | **N/A** |
| [CVE&#8209;2026&#8209;30957](CVE-2026-30957/) | **OneUptime Synthetic Monitor RCE via exposed Playwright browser object** | **N/A** |
| [CVE&#8209;2026&#8209;41268](CVE-2026-41268/) | **Flowise: Flowise Parameter Override Bypass Remote Command Execution** | **N/A** |
| [CVE&#8209;2026&#8209;1470](CVE-2026-1470/) | **Authenticated users can bypass the Expression sandbox mechanism to achieve full remote code execution on n8n’s main node.** | **N/A** |
| [CVE&#8209;2026&#8209;2652](CVE-2026-2652/) | **Authentication Bypass in mlflow/mlflow** | **N/A** |
| [CVE&#8209;2026&#8209;23478](CVE-2026-23478/) | **Cal.com has an Authentication Bypass via Unvalidated Email in Custom JWT Callback** | **N/A** |
| [CVE&#8209;2026&#8209;41070](CVE-2026-41070/) | **openvpn-auth-oauth2 returns FUNC\_SUCCESS on client-deny, allowing unauthenticated VPN access** | **N/A** |
| [CVE&#8209;2026&#8209;30966](CVE-2026-30966/) | **Parse Server role escalation and CLP bypass via direct \`\_Join\` table write** | **N/A** |
| [CVE&#8209;2026&#8209;160662](CVE-2026-160662/) | **Atlantis 0.30.0 before 0.50.0 OS Command Injection via External Team Allowlist** | **N/A** |
| [CVE&#8209;2026&#8209;161908](CVE-2026-161908/) | **XWiki Platform Notifications Application vulnerable to unauthenticated remote code execution via XWikiUserNotificationsSheet** | **N/A** |
| [CVE&#8209;2026&#8209;160651](CVE-2026-160651/) | **sshpiper before 1.6.4 Authentication Bypass via kubernetes and yaml Plugin TestPassword** | **N/A** |
| [CVE&#8209;2026&#8209;152498](CVE-2026-152498/) | **WordPress PublishPress Revisions plugin &lt; 4.4.2 - SQL Injection vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;160657](CVE-2026-160657/) | **Papercut SMTP 8.0.0 before 8.1.1 Unauthenticated RCE via Rules API** | **N/A** |
| [CVE&#8209;2026&#8209;160675](CVE-2026-160675/) | **Magic before 24.5.19 Account Takeover via change-password Endpoint** | **N/A** |
| [CVE&#8209;2026&#8209;63468](CVE-2026-63468/) | **OpenAM: Remote code execution via XACML policy import** | **N/A** |
| [CVE&#8209;2026&#8209;126502](CVE-2026-126502/) | **Omada Controller Unsafe Reflection Remote Code Execution** | **N/A** |

26 of the 365 indexed packages record a bypass or incomplete-fix finding.

## Typical package layout

```
CVE-YYYY-XXXXX/
├── README.md                    # Full writeup - root cause, attack chain, fix analysis
├── Dockerfile.vulnerable        # Vulnerable target container
├── docker-compose.yml           # One command to stand up the lab
├── intel_brief.md               # CVE intelligence from EIP
├── vulnerability_analysis.md    # Root cause trace and fix assessment
├── lab_build_report.md          # Lab setup details and runtime notes
├── poc_verification_report.md   # Test results: vulnerable vs patched
├── exploit.py / poc.py / *.rb   # Standalone PoC files (layout varies by target)
├── docker-compose-patched.yml   # Optional patched-target lab for bypass analysis
├── bypass_analysis.md           # Optional, when the fix didn't hold
└── screenshots / setup helpers  # Optional assets and helper scripts
```

Each CVE directory is designed as an independent package. There are no shared
cross-CVE runtime libraries.

## Setup

There is no repository-wide install step. Most labs require:

- Docker + Docker Compose
- Python 3 (for running PoC scripts)

Individual packages can require additional target-specific setup. Check their
README before building or running anything.

## Usage

Use these materials only in an isolated environment you control. Do not run
them against third-party systems without explicit written authorization.

Start with the per-CVE README. Most Docker-backed entries follow this pattern:

```bash
cd CVE-YYYY-XXXXX

# Build and run the lab
docker compose build
docker compose up -d

# Read the target-specific instructions
sed -n '1,200p' README.md

# Run the exploit command documented for that lab
# Examples vary by target: python3 poc.py, python3 exploit.py, ruby exploit.rb, etc.

# Tear it down
docker compose down
```

Check the individual README for exploit filename, ports, credentials, patched-target workflow, and any required helper setup.

## How entries are produced

These packages come out of [Forge v4](https://github.com/exploitintel/eip-cve-public-v4), which takes a CVE number and drives it through a supervised research run backed by the [EIP MCP server](https://exploit-intel.com/blog/posts/introducing-eip-mcp-server/) for vulnerability intelligence.

Forge is not an autonomous exploit factory. An operator decides what enters the queue, when labs run, which model provider is used, whether the evidence is strong enough, and whether anything is published at all. Earlier entries here were produced by CVEForge, the Shannon-derived pipeline that Forge replaced; Forge v4 shares no code with it.

A run moves through these phases:

1. **Intel** - Pull CVE intelligence from EIP, clone the repo, identify the vulnerable version
2. **Source review** - Read the fix diff, trace the vulnerable code path, assess fix completeness
3. **Lab build** - Generate the container definitions and stand up isolated vulnerable and fixed controls
4. **Bounded proof** - Write the PoC and validate it against the vulnerable target, then against the fixed one
5. **Bypass and variant analysis** *(conditional)* - Where the fix looks narrow, try to break the patched target
6. **QA and independent claim review** - Check the evidence supports every claim made
7. **Publication package** *(optional)* - Prepare the writeup and material an operator can choose to publish

The lab-build phase is usually the bottleneck.

### Publishing a new entry

To publish a new CVE entry:
1. Copy the generated `CVE-YYYY-XXXXX/` directory into the repo root
2. Add an entry to the CVE table in `README.md` (sorted by CVSS descending within each score tier)
3. Update the summary line at the bottom of the table if bypass count changed
4. Branch, PR, review - never push directly to `main`

**Never push directly to `main`.** All changes go through a branch and PR.

```bash
git checkout -b <branch-name>
# make changes
git push origin <branch-name>
gh pr create
```

PRs require review before merge.

## Related reading

The full story, in order:

1. [Building an Exploit Intelligence Platform from Scratch](https://exploit-intel.com/blog/posts/building-exploit-intel-from-scratch/)
2. [Teaching AI to Talk Exploits](https://exploit-intel.com/blog/posts/teaching-ai-to-talk-exploits/)
3. [Introducing the EIP MCP Server](https://exploit-intel.com/blog/posts/introducing-eip-mcp-server/)
4. [From CVE to Bypass with MCP](https://exploit-intel.com/blog/posts/from-cve-to-bypass-with-mcp/)
5. [CVEForge: From Shannon to Autonomous PoC](https://exploit-intel.com/blog/posts/cveforge-from-shannon-to-autonomous-poc/)
6. [Zero to RCE: Autonomous Exploit Development Across Three Vulnerability Classes](https://exploit-intel.com/blog/posts/zero-to-rce-autonomous-exploit-development/)
7. [Five CVEs, Three Bypasses: A Java Case Study](https://exploit-intel.com/blog/posts/five-cves-three-bypasses-java-case-study/)
8. [Foreman Command Injection and Telnetd Privilege Escalation](https://exploit-intel.com/blog/posts/two-cves-two-outcomes-foreman-command-injection-telnetd-privilege-escalation/)
9. [WinForge vs. the Windows Kernel: Hunting CVE-2026-24289](https://exploit-intel.com/blog/posts/cve-2026-24289-winforge-kernel-iocp-race-condition/)
10. [CVE-2026-41940: cPanel & WHM Pre-Auth RCE - Two Write Paths, One Filter](https://exploit-intel.com/blog/posts/cve-2026-41940-cpanel-whm-auth-bypass/)

## Disclaimer

These proof-of-concept materials are provided for **authorized security testing and educational purposes only**. They exist to help defenders understand, detect, and remediate vulnerabilities in their environments.

**Do not** use these tools against systems you do not own or have explicit written authorization to test. Unauthorized access to computer systems is illegal in most jurisdictions.

The authors assume no liability for misuse. This project follows responsible disclosure practices.

## License

[MIT](LICENSE)
