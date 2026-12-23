# **Bug Bounty: Practical Reconnaissance & Attack Surface Mapping**

The objective of reconnaissance is simple: **build a comprehensive understanding of the application's attack surface before attempting exploitation.**

I'll structure this as an actual workflow rather than a collection of random tools.

## **Phase 1: Understand the target and its scope**

Start here

| Task                         | Tools                          | What to do                                                               |
| ---------------------------- | ------------------------------ | ------------------------------------------------------------------------ |
| 1. Scope analysis            | Bugcrowd, HackerOne            | Identify in-scope domains, excluded assets, rules and restrictions.      |
| 2. Domain discovery          | `crt.sh`, Google               | Identify the organization's domains and subdomains.                      |
| 3. Technology identification | Wappalyzer, WhatWeb, BuiltWith | Identify frameworks, servers, CMS, CDN and technologies.                 |
| 4. Initial fingerprinting    | `httpx`, `curl`, Nmap          | Check HTTP/HTTPS, status codes, redirects, headers and exposed services. |

Useful commands:

```bash
# Check HTTP response
curl -I https://target.com

# Technology fingerprinting
whatweb https://target.com

# Identify HTTP services on discovered hosts
httpx -l subdomains.txt -sc -title -tech-detect
```

## **Phase 2: Subdomain and infrastructure enumeration**

Expand the attack surface

| Task                             | Tools                  | What to do                                           |
| -------------------------------- | ---------------------- | ---------------------------------------------------- |
| 5. Passive subdomain enumeration | Subfinder, Amass       | Discover subdomains from public sources.             |
| 6. Certificate transparency      | crt.sh                 | Discover domains from SSL/TLS certificates.          |
| 7. Active subdomain enumeration  | Amass, DNS brute-force | Find additional subdomains through DNS enumeration.  |
| 8. DNS enumeration               | `dig`, `dnsx`          | Identify A, AAAA, CNAME, MX, NS and TXT records.     |
| 9. Live host identification      | httpx                  | Identify which discovered subdomains are responding. |
| 10. Port scanning                | Nmap, Naabu            | Identify exposed services and non-standard ports.    |

Useful commands:

```bash
subfinder -d target.com -all -o subdomains.txt

# DNS resolution
dnsx -l subdomains.txt -a -aaaa -cname -resp

# Identify live web servers
httpx -l subdomains.txt -sc -title -tech-detect -o live.txt

# Port discovery
naabu -list live.txt -top-ports 1000 -o ports.txt
```

**What you're looking for:**

- `dev.target.com`
- `staging.target.com`
- `api.target.com`
- `admin.target.com`
- `old.target.com`
- `vpn.target.com`

These assets may expose functionality that isn't available on the primary website.

## **Phase 3: Application crawling and endpoint discovery**

High-value reconnaissance

This is where you start understanding the actual application.

| Task                         | Tools                      | What to do                                            |
| ---------------------------- | -------------------------- | ----------------------------------------------------- |
| 11. Manual browsing          | Burp Suite Proxy           | Browse every accessible feature and capture requests. |
| 12. Automated crawling       | Burp Suite Crawler, Katana | Discover pages, links and endpoints.                  |
| 13. JavaScript discovery     | Katana, waybackurls        | Discover JavaScript files and historical URLs.        |
| 14. Endpoint extraction      | LinkFinder, xnLinkFinder   | Extract API endpoints and paths from JavaScript.      |
| 15. Historical URL discovery | gau, waybackurls           | Find previously indexed URLs and forgotten endpoints. |
| 16. Parameter discovery      | Arjun, Param Miner         | Identify hidden or undocumented parameters.           |

Useful commands:

```bash
# Crawl the application
katana -u https://target.com -d 5 -jc -o crawled.txt

# Historical URLs
gau target.com > urls.txt

# Parameter discovery
arjun -u https://target.com/api/search -m GET
```

**Important:** Don't just collect URLs. Classify them.

For example:

| Endpoint            | Functionality       | Interesting parameters |
| ------------------- | ------------------- | ---------------------- |
| `/api/user/profile` | User profile        | userId                 |
| `/api/orders`       | Order management    | orderId                |
| `/api/search`       | Search              | query                  |
| `/api/upload`       | File upload         | filename               |
| `/api/admin/users`  | User administration | role, id               |

This classification becomes your testing roadmap.

## **Phase 4: JavaScript and API reconnaissance**

Extremely important

Modern web applications expose a substantial amount of application logic through JavaScript and API requests.

| Task                            | Tools                    | What to do                                                       |
| ------------------------------- | ------------------------ | ---------------------------------------------------------------- |
| 17. JS file collection          | Katana, Burp             | Collect JavaScript assets.                                       |
| 18. JS endpoint extraction      | LinkFinder, xnLinkFinder | Extract API routes and hidden paths.                             |
| 19. Secret discovery            | SecretFinder, TruffleHog | Look for accidentally exposed credentials and tokens.            |
| 20. API documentation discovery | Browser, Burp, ffuf      | Look for Swagger, OpenAPI, GraphQL documentation.                |
| 21. API mapping                 | Burp Suite, Postman      | Understand HTTP methods, parameters, headers and request bodies. |
| 22. GraphQL discovery           | InQL, Burp Suite         | Identify GraphQL endpoints and schema exposure where permitted.  |

Look for paths such as:

```plaintext
/swagger
/swagger-ui
/api-docs
/openapi.json
/graphql
/graphiql
```

Pay particular attention to:

- API endpoints that aren't linked from the UI.
- Hidden administrative functionality.
- User-controlled identifiers.
- Authentication and authorization headers.
- Different API versions, such as `/api/v1/` and `/api/v2/`.

## **Phase 5: Authentication and session mapping**

Now understand how the application identifies and authenticates users.

| Task                        | Tools              | What to do                                              |
| --------------------------- | ------------------ | ------------------------------------------------------- |
| 23. Registration analysis   | Burp Suite         | Inspect registration and account creation.              |
| 24. Login analysis          | Burp Suite         | Understand authentication requests and responses.       |
| 25. Session analysis        | Burp Suite, jwt.io | Inspect cookies, JWTs, expiration and session behavior. |
| 26. Password reset analysis | Burp Suite         | Map password recovery and verification workflows.       |
| 27. OAuth analysis          | Burp Suite         | Identify OAuth flows, redirect URIs and token handling. |
| 28. Role identification     | Burp Suite         | Understand user, admin and other privilege levels.      |

Create accounts with different roles if the program permits it.

Map:

- Anonymous user
- Authenticated user A
- Authenticated user B
- Privileged user

This is particularly useful when testing IDOR, BOLA and privilege escalation.

## **Phase 6: Content and hidden resource discovery**

| Task                       | Tools             | What to do                                                       |
| -------------------------- | ----------------- | ---------------------------------------------------------------- |
| 29. Directory discovery    | ffuf, Feroxbuster | Find hidden directories and files.                               |
| 30. File discovery         | ffuf              | Search for configuration files, backups and forgotten resources. |
| 31. Virtual host discovery | ffuf              | Identify additional virtual hosts.                               |
| 32. Backup discovery       | ffuf, dirsearch   | Look for backup files and old application artifacts.             |
| 33. Cloud asset discovery  | Cloud_enum        | Identify potentially exposed cloud assets within scope.          |

Example:

```bash
ffuf -u https://target.com/FUZZ \
-w /path/to/wordlist.txt \
-mc 200,204,301,302,307,401,403
```

Use conservative request rates and respect the bug bounty program's restrictions.

## **Phase 7: Build your vulnerability testing roadmap**

At this point, stop blindly collecting endpoints.

You should have enough information to start testing systematically.

| Attack surface   | Vulnerabilities to investigate                                  |
| ---------------- | --------------------------------------------------------------- |
| Authentication   | Authentication bypass, weak recovery, MFA flaws                 |
| Authorization    | IDOR, BOLA, privilege escalation                                |
| Input parameters | SQLi, XSS, SSTI, command injection                              |
| File uploads     | Extension bypass, unrestricted uploads, file processing flaws   |
| APIs             | Mass assignment, excessive data exposure, broken access control |
| Business logic   | Price manipulation, workflow bypass, race conditions            |
| SSRF             | URL-fetching functionality, webhook integrations                |
| Configuration    | Exposed credentials, debug endpoints, sensitive files           |
| Sessions         | Session fixation, token leakage, improper invalidation          |

## **Your practical reconnaissance toolkit**

You don't need 50 tools. These are the tools I'd prioritize learning.

**Core toolkit**

[Burp Suite Professional](https://images.openai.com/static-rsc-4/18jb0QiGaWVBQHDh652KS13Ddnl50hItn3V6po6HEvNVh06KGfSKDxDiKZjppTM67_u7rkIpRn7mykKfx7YWoRGbrkZ0g0dpiCT7Zw0XQo6QGnSFYNm8gqZAKwRaAG6nXs32px8F4V6_EcTnt9toGtGw_TsoQ_7U4aTCQapxnek?purpose=inline)

**1. Burp Suite**

Intercepting, mapping and analyzing web traffic. Your primary tool.

[projectdiscovery/subfinder | StepSecurity](https://images.openai.com/static-rsc-4/BQVfQVf4JRY4XboN8U_nEvZ7eoOZtZu1gEL323Lm12rnm6jFErAqFeq8q6_r-A0Xw-E_Ydrs2joEkly_GJSnTawRE_SicYEaqwBlGM--4Iw2G4q1Y_qHb1J7xpkdPBiaZcjIe0N-DMjWg4ftHSD4sx5HoXS3UvAvmy4Q0jOJE8c?purpose=inline)

**2. Subfinder**

Passive subdomain enumeration.

[GitHub - projectdiscovery/httpx: httpx is a fast and multi-purpose HTTP toolkit that allows running multiple probes using the retryablehttp library. · GitHub](https://images.openai.com/static-rsc-4/bxPFikNXvrr3fadpP1Nv4nxWuEOvIgJi2BoQx0qtC_vBRZyIIL5hjrMX3QBtDDCBRKRk-Ehqh3PKJwzUcmPPdIuekzh8rVjuqiEzScZMi_zq97e-15tPeu3Wx3jvqHCoc-UazWsX2V4aKdPdkLRsWvgjHBaG7etHhBB-De8i_QU?purpose=inline)

**3. httpx**

Live host detection and HTTP fingerprinting.

[Introducing Katana: The CLI web crawler from PD — ProjectDiscovery Blog](https://images.openai.com/static-rsc-4/sMs3ahp6aRbfT-nTZ8i4EW8ClsNyDOeWTV8R3BJ2RgFpiqEE0fHWO7qiEdVdFUq-kBSy3OBdbZIQgpN-cWWg1Y7k4rHlF-p9fxeYt8Et0--YHCVcRfQFyV0U1Rfwkuq8jKMXgrVffTyQpjhBihDnWSrT8hJ_UJKqpP-OZIxaF_4?purpose=inline)

**4. Katana**

Web crawling and endpoint discovery.

[ffuf (Kali Linux Web Fuzzer): Fuzz Faster U Fool — A Hilarious Tutorial | by CyferNest Sec | Medium](https://images.openai.com/static-rsc-4/-6MYKNSQCXgjHreuYNWijNQXQ0hf-CKKWr9UKopbcipnj0VwebZJhGDqmhZmXzVRKI0rJUO9LLmHWvi4HW-Y-xgeFWpW8O0JzthBa6qCJYRVxPqBzXnoWUnaBc6ssW-NpDht_weE0-RsVv-R2DzPlKG5_KP4Limhu1I4lL2Sv8g?purpose=inline)

**5. ffuf**

Directory, parameter and virtual host fuzzing.

["Tech - NMAP Logo" Sticker for Sale by Veganarchism | Redbubble](https://images.openai.com/static-rsc-4/wyBfeSXZ0SsvQVu6tjvJJN6X1l44AJsw--sMIsCumUWIKep1uYKEyoqVpb_pTwNNsW1dmf39wB324goQS3wSL_A2k7LFgkpfKexvihtBtmvFnP_OvOxqDc6q-mIj_jQO_YFgttkujmxnMGgY-6OEXvyKCq5hTdjQBmkCcgUmizg?purpose=inline)

**6. Nmap**

Port and service enumeration.

[S0md3v Arjun | MAGI//ARCHIVE](https://images.openai.com/static-rsc-4/xT96w_6S3bOfIGO-dsNNOhp2zHf5vunFCWMUFN7BU2nrk6PTssMdN940bsn0hJLzAmgheHRJdWLAAF1aWL7QUKrCix-dLFknhzt2v9QN7m7Z-qcJ3ksrhWbhwkmtLhFG4LSFliD40OJkDWilrg_tEqwCD3LxfLFDZyHCqLeRxgU?purpose=inline)

**7. Arjun**

Hidden HTTP parameter discovery.

[Nuclei by ProjectDiscovery (@pdnuclei) on X](https://images.openai.com/static-rsc-4/6E9AhrLumptQR1Dub36OQRlr3wmqUeWK8tdHibsVmMOJgJjEoiCK2idvQlfx-4zBA8zbGGNRs8dNpJ6n15laE2OjTjb2N8IshkumWjZIvOa18A3ZkcBCVm4sOBhZ8XGSiLlNrcgu_Kf0cnujBpkIvcZ1lue45IN3qA3j3Ds2YEg?purpose=inline)

**8. Nuclei**

Template-based vulnerability detection and misconfiguration checks.

## **The actual workflow I would follow**

If I were given a new bug bounty target today, this would be my execution sequence:

1. **Understand scope**

   Identify allowed domains, exclusions and testing restrictions.
2. **Enumerate subdomains**

   Subfinder → Amass → DNSx.
3. **Identify live infrastructure**

   httpx → Naabu → Nmap.
4. **Crawl applications**

   Katana + Burp Suite.
5. **Collect endpoints**

   gau + LinkFinder + JavaScript analysis.
6. **Discover hidden resources**

   ffuf + Arjun.
7. **Map authentication and roles**

   Burp Suite + multiple authorized test accounts.
8. **Build an endpoint inventory**

   Categorize APIs, parameters, roles and functionality.
9. **Start vulnerability testing**

   Prioritize IDOR/BOLA, authentication, access control and business logic.

## **One important recommendation**

Don't confuse reconnaissance with vulnerability scanning.

A hunter who discovers 10,000 URLs but doesn't understand what those endpoints do has a weaker advantage than someone who understands 100 endpoints, their parameters, their authorization requirements and their business logic.

**Your most valuable reconnaissance deliverable should be an attack surface inventory**, ideally containing:

- Domain and subdomain
- Endpoint and HTTP method
- Parameters and request body
- Authentication requirement
- User role / ownership requirement
- Functionality
- Interesting observations
- Vulnerability testing status

That inventory becomes your working document throughout the engagement.

Useful learning resources:

- [PortSwigger Web Security Academy](https://portswigger.net/web-security?utm_source=chatgpt.com)
- [ProjectDiscovery tools](https://github.com/projectdiscovery?utm_source=chatgpt.com)
- [HackTricks](https://book.hacktricks.wiki/?utm_source=chatgpt.com)
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings?utm_source=chatgpt.com)

All active testing should remain within the program's authorized scope and rate limits.
