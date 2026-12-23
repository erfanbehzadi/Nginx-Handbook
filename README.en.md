# Nginx Handbook — English Index

This repository is an extensive **Persian-language** learning resource for Nginx. It covers HTTP and web-server fundamentals, Linux administration, reverse proxying, load balancing, TLS, caching, security, Docker, backend application delivery, and module references.

**Language note:** The chapter content is currently written in Persian. This English index describes the structure and links directly to the original chapters; it is not a translated edition.

## Learning paths

- **New to Nginx:** Start with [Part 1 — Fundamentals](#part-1--fundamentals), then continue with the basic DevOps scenarios.
- **DevOps / system administration:** Review the fundamentals, then use [Part 2](#part-2--basic-devops-and-sysadmin-scenarios) and [Part 3](#part-3--advanced-devops-and-sysadmin-scenarios).
- **Backend developers:** Review the HTTP and Nginx fundamentals, then continue with [Part 4 — Backend scenarios](#part-4--backend-developer-scenarios).
- **Looking up a directive or module:** Use [Part 5 — Module reference](#part-5--module-by-module-reference) and the [cheat sheets](#cheat-sheets).

## Part 1 — Fundamentals

1. [Web servers and HTTP](./01-web-server-http.md)
2. [What is Nginx?](./02-what-is-nginx.md)
3. [Installing Nginx](./03-installation.md)
4. [Nginx files and directory structure](./04-file-structure.md)
5. [Nginx administration commands](./05-management-commands.md)
6. [Configuration anatomy: directives and contexts](./06-config-anatomy.md)
7. [Virtual hosts, reverse proxy, and logs](./07-vhost-proxy-logs.md)
8. [Nginx master/worker architecture](./08-architecture-deep-dive.md)
9. [Nginx variables](./09-variables.md)
10. [Nginx modules and source installation](./10-modules-source-install.md)

## Part 2 — Basic DevOps and sysadmin scenarios

1. [Serving a static website](./scenarios-devops-basic/01-static-website.md)
2. [Hosting multiple domains](./scenarios-devops-basic/02-multiple-domains.md)
3. [Reverse proxying an application](./scenarios-devops-basic/03-reverse-proxy-app.md)
4. [Load balancing application instances](./scenarios-devops-basic/04-load-balancing.md)
5. [TLS with Let's Encrypt and Certbot](./scenarios-devops-basic/05-ssl-lets-encrypt.md)
6. [HTTP-to-HTTPS and hostname redirects](./scenarios-devops-basic/06-redirects.md)
7. [Response caching with proxy_cache](./scenarios-devops-basic/07-caching.md)
8. [Rate limiting](./scenarios-devops-basic/08-rate-limiting.md)
9. [Gzip compression](./scenarios-devops-basic/09-gzip-compression.md)
10. [Security headers](./scenarios-devops-basic/10-security-headers.md)
11. [Monitoring and troubleshooting common errors](./scenarios-devops-basic/11-monitoring-troubleshooting.md)
12. [Advanced logging and syslog](./scenarios-devops-basic/12-advanced-logging.md)

## Part 3 — Advanced DevOps and sysadmin scenarios

1. [TCP/UDP load balancing with the Stream module](./scenarios-devops-advanced/01-tcp-udp-load-balancing.md)
2. [GeoIP-based access rules](./scenarios-devops-advanced/02-geoip.md)
3. [HTTP/2 and an introduction to HTTP/3](./scenarios-devops-advanced/03-http2.md)
4. [Access control and Basic Authentication](./scenarios-devops-advanced/04-access-control.md)
5. [CORS configuration](./scenarios-devops-advanced/05-cors.md)
6. [Secure and expiring links](./scenarios-devops-advanced/06-secure-links.md)
7. [Rewrite rules and clean URLs](./scenarios-devops-advanced/07-rewrite-pretty-urls.md)
8. [Using Nginx as a simple API gateway](./scenarios-devops-advanced/08-api-gateway.md)
9. [Running Nginx with Docker](./scenarios-devops-advanced/09-docker.md)
10. [Ansible automation introduction](./scenarios-devops-advanced/10-ansible-intro.md)
11. [WordPress deployment case study](./scenarios-devops-advanced/11-case-study-wordpress.md)
12. [Advanced troubleshooting](./scenarios-devops-advanced/12-advanced-troubleshooting.md)

## Part 4 — Backend developer scenarios

Examples focus on placing Nginx in front of Python and Go services.

1. [Python applications with Gunicorn](./scenarios-backend/01-python-gunicorn.md)
2. [Reverse proxy for Go applications](./scenarios-backend/02-go-reverse-proxy.md)
3. [Serving static and media files](./scenarios-backend/03-static-media-serving.md)
4. [WebSocket support](./scenarios-backend/04-websocket.md)
5. [Timeouts and buffers](./scenarios-backend/05-timeouts-buffers.md)
6. [Multiple application versions and blue-green delivery](./scenarios-backend/06-multiple-instances-blue-green.md)
7. [FastCGI for Python](./scenarios-backend/07-fastcgi-python.md)
8. [gRPC with Nginx](./scenarios-backend/08-grpc-go.md)
9. [CORS: Nginx versus application code](./scenarios-backend/09-cors-backend-perspective.md)
10. [Containerizing Python and Go applications with Compose](./scenarios-backend/10-docker-compose-python-go.md)
11. [Final API gateway case study](./scenarios-backend/11-final-case-study.md)

## Part 5 — Module-by-module reference

A compact reference to additional Nginx modules, key directives, and short examples.

1. [Content modules](./module-reference/01-content-modules.md)
2. [Access and client-detection modules](./module-reference/02-access-detection-modules.md)
3. [Map and split_clients](./module-reference/03-map-split-clients.md)
4. [Advanced upstream configuration](./module-reference/04-advanced-upstream.md)
5. [Mail proxy module](./module-reference/05-mail-proxy-module.md)
6. [NJS scripting](./module-reference/06-njs-scripting.md)
7. [Advanced Stream modules](./module-reference/07-advanced-stream-modules.md)
8. [Media streaming with MP4 and HLS](./module-reference/08-media-streaming.md)
9. [Perl and XSLT modules](./module-reference/09-perl-xslt-modules.md)
10. [Advanced source compilation and packaging](./module-reference/10-deep-source-compilation.md)

## Cheat sheets

- [Cheat-sheet index](./cheatsheet/00-index.md)
- [Installation, CLI, and signals](./cheatsheet/01-installation-cli-signals.md)
- [Configuration structure and core events](./cheatsheet/02-config-structure-core-events.md)
- [Proxying, upstreams, and load balancing](./cheatsheet/03-proxy-upstream-loadbalancing.md)
- [TLS and security hardening](./cheatsheet/04-ssl-security-hardening.md)
- [Caching, compression, headers, and rewrites](./cheatsheet/05-caching-compression-headers-rewrite.md)
- [Logging, variables, and map](./cheatsheet/06-logging-variables-map.md)
- [Stream, mail, NJS, and status codes](./cheatsheet/07-stream-mail-njs-status-codes.md)
- [Performance and common pitfalls](./cheatsheet/08-performance-gotchas.md)
- [Recipes and quick solutions](./cheatsheet/09-recipes-quick-solutions.md)
- [Regex and Apache migration](./cheatsheet/10-regex-apache-migration.md)
- [Full configuration skeleton](./cheatsheet/11-full-config-skeleton.md)

---

[Back to the Persian README](./README.md) · [Browse all chapters](https://github.com/erfanbehzadi/Nginx-Handbook)
