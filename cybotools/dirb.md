# **DIRB: Practical CTF & Web Content Enumeration Guide**

**Purpose:** A practical reference manual for using `dirb` during CTFs, penetration testing labs, and authorized web application security assessments.

DIRB is a web content scanner that performs **directory and file brute-forcing**. It takes a target URL and a wordlist, then sends HTTP requests to discover resources that may not be linked from the website.

## **1. Basic syntax**

```
dirb <URL> [WORDLIST] [OPTIONS]
```

Example:

```
dirb http://10.49.166.50/
```

Using a custom wordlist:

```
dirb http://10.49.166.50/ /usr/share/wordlists/dirb/common.txt
```

Using SecLists:

```
dirb http://10.49.166.50/ /usr/share/Wordlists/SecLists/Discovery/Web-Content/common.txt
```

**How it works:**

1. DIRB reads entries from the wordlist.
2. Constructs URLs using each entry.
3. Sends HTTP requests to the target.
4. Analyzes HTTP responses.
5. Reports potentially interesting resources.

For example, with `admin` in your wordlist:

```
http://10.49.166.50/admin
```

With `config`:

```
http://10.49.166.50/config
```

## **2. Most frequently used commands**

| Requirement                  | Command                                      |
| ---------------------------- | -------------------------------------------- |
| Basic scan                   | `dirb http://target.com/`                    |
| Custom wordlist              | `dirb http://target.com/ wordlist.txt`       |
| Scan HTTPS                   | `dirb https://target.com/`                   |
| Scan a specific directory    | `dirb http://target.com/admin/`              |
| Search PHP files             | `dirb http://target.com/ -X .php`            |
| Search multiple extensions   | `dirb http://target.com/ -X .php,.txt,.html` |
| Save output                  | `dirb http://target.com/ -o results.txt`     |
| Use a proxy                  | `dirb http://target.com/ -p 127.0.0.1:8080`  |
| Follow redirects             | `dirb http://target.com/ -r`                 |
| Ignore specific status codes | `dirb http://target.com/ -N 404`             |

## **3. Important flags and options**

These are the options worth remembering for regular CTF usage.

### **A. File extensions:&#x20;**`-X`**&#x20;and&#x20;**`-x`

One of the most useful features in CTFs is discovering files with specific extensions.

`-X`**: Specify extensions directly**

```
dirb http://10.49.166.50/ -X .php
```

Multiple extensions:

```
dirb http://10.49.166.50/ -X .php,.txt,.html,.bak
```

For every word in the wordlist, DIRB also tests the specified extensions.

For example, a word `admin` can produce:

```
/admin
/admin.php
/admin.txt
/admin.html
/admin.bak
```

`-x`**: Load extensions from a file**

```
dirb http://10.49.166.50/ -x extensions.txt
```

Useful extensions to investigate:

| Extension | Potential content              |
| --------- | ------------------------------ |
| `.php`    | PHP application files          |
| `.txt`    | Text files, notes, credentials |
| `.bak`    | Backup files                   |
| `.old`    | Old versions                   |
| `.zip`    | Archives                       |
| `.conf`   | Configuration files            |
| `.sql`    | Database dumps                 |
| `.log`    | Application logs               |
| `.html`   | HTML pages                     |
| `.json`   | API responses or configuration |

### **B. Output and filtering**

| Flag | Purpose                           | Example          |
| ---- | --------------------------------- | ---------------- |
| `-o` | Save scan results                 | `-o results.txt` |
| `-N` | Ignore an HTTP status code        | `-N 404`         |
| `-v` | Show nonexistent pages too        | `-v`             |
| `-S` | Silent mode                       | `-S`             |
| `-l` | Display redirect Location headers | `-l`             |
| `-f` | Fine-tune 404 detection           | `-f`             |

Example:

```
dirb http://10.49.166.50/ \
/usr/share/Wordlists/SecLists/Discovery/Web-Content/common.txt \
-X .php,.txt,.bak \
-N 404 \
-o dirb-results.txt
```

**Important:** A `200 OK` response does not automatically mean a resource is interesting. Likewise, a `403 Forbidden` response can indicate an existing but inaccessible resource.

### **C. Authentication and custom HTTP headers**

These options are particularly useful when testing authenticated web applications.

`-c`**: Supply cookies**

```
dirb http://10.49.166.50/ -c "PHPSESSID=abc123"
```

Useful when you need to scan an application using an authenticated session.

`-H`**: Add custom HTTP headers**

```
dirb http://10.49.166.50/ -H "Authorization: Bearer TOKEN"
```

Another example:

```
dirb http://10.49.166.50/ -H "X-API-Key: YOUR_API_KEY"
```

`-a`**: Customize User-Agent**

```
dirb http://10.49.166.50/ -a "Mozilla/5.0"
```

`-u`**: HTTP authentication**

```
dirb http://10.49.166.50/ -u "username:password"
```

Useful when the web server uses HTTP Basic Authentication.

### **D. Proxy configuration**

`-p`**: Route requests through a proxy**

```
dirb http://10.49.166.50/ -p 127.0.0.1:8080
```

This is useful when you want to inspect DIRB's HTTP requests and responses through Burp Suite.

[Everyone Needs an HTTP Proxy for Debugging - Huli's blog](https://images.openai.com/static-rsc-4/3lKzv8K4RZoH_TFcBzAeEWzBl0i51yfG_qCqNIP4PAj-P8x02VPnoq6M98yfbA_4Mfh0BwLiRjU2PpjtPHDh1OmIZ1dCKMl4zCV7XCpKR0Sm_ue0rB37qVR1w6rdLlDPNCTSkwvVf8fOTOKuKfsHj9WEabtLSdi8cbfWyMdW2eA?purpose=inline)

[blog.huli.tw](https://blog.huli.tw/2025/04/23/en/everyone-need-a-http-proxy-to-debug/?utm_source=chatgpt.com)

`-P`**: Proxy authentication**

```
dirb http://10.49.166.50/ -p 127.0.0.1:8080 -P "user:password"
```

### **E. Recursion and request behavior**

| Flag | Purpose                                     |
| ---- | ------------------------------------------- |
| `-r` | Disable recursive scanning                  |
| `-R` | Interactive recursion                       |
| `-z` | Add delay between requests in milliseconds  |
| `-i` | Case-insensitive search                     |
| `-t` | Do not force trailing `/` on URLs           |
| `-w` | Continue despite warning messages           |
| `-b` | Preserve `/../` and `/./` sequences in URLs |

Example: disable recursion:

```
dirb http://10.49.166.50/ -r
```

Example: introduce a 500 ms delay:

```
dirb http://10.49.166.50/ -z 500
```

**Important distinction:** DIRB performs recursive scanning by default. `-r` disables it. It does not enable redirects.

## **4. Practical CTF workflows**

These are reusable commands worth keeping in your notes.

**Workflow 1: Basic reconnaissance**

```
dirb http://10.49.166.50/
```

Start with the default wordlist and observe the discovered directories.

**Workflow 2: Directory and extension enumeration**

```
dirb http://10.49.166.50/ \
/usr/share/Wordlists/SecLists/Discovery/Web-Content/common.txt \
-X .php,.txt,.bak,.zip
```

**Workflow 3: Enumerate a discovered directory**

Suppose you discover `/admin/`.

```
dirb http://10.49.166.50/admin/
```

This searches for resources inside that directory.

**Workflow 4: Authenticated enumeration**

```
dirb http://10.49.166.50/ \
-w /usr/share/Wordlists/SecLists/Discovery/Web-Content/common.txt \
-c "PHPSESSID=YOUR_SESSION_ID" \
-X .php,.txt
```

Note: DIRB does not support the `-w` wordlist flag. Use the wordlist as the second positional argument:

```
dirb http://10.49.166.50/ \
/usr/share/Wordlists/SecLists/Discovery/Web-Content/common.txt \
-c "PHPSESSID=YOUR_SESSION_ID" \
-X .php,.txt
```

**Workflow 5: Save results for later analysis**

```
dirb http://10.49.166.50/ \
/usr/share/Wordlists/SecLists/Discovery/Web-Content/common.txt \
-o results.txt
```

## **5. Understanding HTTP response codes**

During enumeration, you will encounter different HTTP status codes.

| Status | Meaning               | What to investigate               |
| ------ | --------------------- | --------------------------------- |
| 200    | OK                    | Resource is accessible            |
| 301    | Moved Permanently     | Redirect destination              |
| 302    | Found                 | Temporary redirect                |
| 401    | Unauthorized          | Authentication required           |
| 403    | Forbidden             | Resource may exist, access denied |
| 404    | Not Found             | Resource not found                |
| 500    | Internal Server Error | Possible application-side issue   |

**CTF tip:** Never immediately discard a `403` response. It might reveal an interesting administrative endpoint or restricted resource.

## **6. Important wordlists**

SecLists is particularly useful for web content discovery.

| Wordlist                            | Use case                             |
| ----------------------------------- | ------------------------------------ |
| `common.txt`                        | General directory discovery          |
| `big.txt`                           | Broader content discovery            |
| `directory-list-2.3-small.txt`      | Directory enumeration                |
| `directory-list-2.3-medium.txt`     | More extensive directory enumeration |
| `raft-small-files.txt`              | File discovery                       |
| `raft-small-directories.txt`        | Directory discovery                  |
| `common-api-endpoints-mazen160.txt` | API endpoint discovery               |

Typical location:

```
/usr/share/Wordlists/SecLists/Discovery/Web-Content/
```

Find available wordlists:

```
find /usr/share/Wordlists/SecLists/Discovery/Web-Content/ -type f
```

## **7. DIRB limitations and practical considerations**

- DIRB is a content discovery tool, not a vulnerability scanner.
- It does not automatically exploit discovered vulnerabilities.
- It relies heavily on the quality of your wordlist.
- Recursive scanning can generate a substantial number of requests.
- HTTP response codes alone cannot establish whether a resource is genuinely useful.
- Some applications return identical responses for nonexistent URLs. This can create false positives.
- DIRB does not offer a Gobuster-style `-t` thread-count option.

Use it only against systems you own or are explicitly authorized to assess.

## **8. Quick-reference cheat sheet**

Most useful flags for CTFs

| Flag | Remember it as          |
| ---- | ----------------------- |
| `-X` | Extensions              |
| `-x` | Extensions file         |
| `-o` | Output                  |
| `-N` | Ignore HTTP status      |
| `-c` | Cookie                  |
| `-H` | Custom header           |
| `-a` | User-Agent              |
| `-u` | HTTP credentials        |
| `-p` | Proxy                   |
| `-r` | Disable recursion       |
| `-R` | Interactive recursion   |
| `-z` | Delay                   |
| `-l` | Location header         |
| `-v` | Show nonexistent pages  |
| `-S` | Silent mode             |
| `-f` | Fine-tune 404 detection |

## **9. Your go-to CTF command**

If you remember only one command, remember this:

```
dirb http://10.49.166.50/ \
/usr/share/Wordlists/SecLists/Discovery/Web-Content/common.txt \
-X .php,.txt,.bak,.zip \
-o dirb-results.txt
```

This gives you a useful starting point for directory and file enumeration.

## **10. Further reading**

- [Kali Linux: DIRB documentation](https://www.kali.org/tools/dirb/?utm_source=chatgpt.com)
- [Ubuntu: DIRB manual (man page)](https://manpages.ubuntu.com/manpages/focal/man1/dirb.1.html?utm_source=chatgpt.com)
- [Debian: DIRB command reference](https://manpages.debian.org/unstable/dirb/dirb.1.en.html?utm_source=chatgpt.com)

**One final recommendation:** Learn to interpret the HTTP responses, not just operate the tool. In CTFs, the real skill is correlating discovered endpoints, authentication boundaries, backup files, configuration leaks, and application behavior to identify the next attack surface.
