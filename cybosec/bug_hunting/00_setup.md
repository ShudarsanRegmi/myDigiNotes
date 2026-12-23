# **Bug Bounty Reconnaissance: Installation Playbook**

This playbook sets up a practical reconnaissance toolkit on Linux (Ubuntu/Kali), using Go for ProjectDiscovery tools and Git for other utilities.

**Scope:** Subdomain enumeration, DNS resolution, HTTP probing, port scanning, crawling, URL discovery, fuzzing, parameter discovery and vulnerability scanning.

## **1. Prerequisites**

```bash
sudo apt update

sudo apt install -y \
    golang-go \
    git \
    curl \
    wget \
    unzip \
    jq \
    python3 \
    python3-pip \
    pipx \
    nmap \
    dnsutils \
    build-essential
```

Make sure Go's binary directory is in your PATH:

```bash
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOPATH/bin' >> ~/.bashrc

source ~/.bashrc

go version
```

If you already have a newer Go installation, use that rather than replacing it with Ubuntu's potentially older package.

## **2. ProjectDiscovery toolkit**

These are the primary tools I'd install.

### **Option A: Recommended installation using PDTM**

ProjectDiscovery maintains its own tool manager. Instead of installing every tool individually, you can install the entire toolkit with two commands.

```bash
go install -v github.com/projectdiscovery/pdtm/cmd/pdtm@latest

# Install all ProjectDiscovery tools
pdtm -install-all
```

To update them later:

```bash
pdtm -update-all
```

Official reference: [ProjectDiscovery installation guide](https://projectdiscovery.io/blog/getting-started-with-projectdiscovery-in-linux-and-windows?utm_source=chatgpt.com).

### **Option B: Install individually**

If you prefer explicitly knowing which tools are installed, use this list.

```bash
# Subdomain enumeration
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest

# DNS resolution
go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest

# HTTP probing
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest

# Port scanning
go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest

# Web crawling
go install -v github.com/projectdiscovery/katana/cmd/katana@latest

# Vulnerability scanning
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest

# TLS enumeration
go install -v github.com/projectdiscovery/tlsx/cmd/tlsx@latest

# Subdomain permutation
go install -v github.com/projectdiscovery/alterx/cmd/alterx@latest

# Subdomain brute-force and resolution
go install -v github.com/projectdiscovery/shuffledns/cmd/shuffledns@latest

# Internet-wide asset discovery
go install -v github.com/projectdiscovery/uncover/cmd/uncover@latest

# ASN enumeration
go install -v github.com/projectdiscovery/asnmap/cmd/asnmap@latest

# CIDR manipulation
go install -v github.com/projectdiscovery/mapcidr/cmd/mapcidr@latest

# Out-of-band vulnerability testing
go install -v github.com/projectdiscovery/interactsh/cmd/interactsh-client@latest

# Historical/passive URL discovery
go install -v github.com/projectdiscovery/urlfinder/cmd/urlfinder@latest
```

You don't need both options. Choose PDTM or individual installation.

**My recommendation:** Use PDTM. It is easier to maintain and update.

## **3. Other essential reconnaissance tools**

These are outside the ProjectDiscovery ecosystem.

```bash
# Fast web fuzzer
go install -v github.com/ffuf/ffuf/v2@latest

# Historical URL discovery
go install -v github.com/lc/gau/v2/cmd/gau@latest

# Wayback Machine URL discovery
go install -v github.com/tomnomnom/waybackurls@latest

# Subdomain enumeration
go install -v github.com/tomnomnom/assetfinder@latest

# Deduplicate output
go install -v github.com/tomnomnom/anew@latest

# URL filtering
go install -v github.com/tomnomnom/qsreplace@latest
```

### **Python-based tools**

```bash
# Ensure pipx is configured
pipx ensurepath

# Hidden HTTP parameter discovery
pipx install arjun

# Directory and file discovery
pipx install dirsearch
```

### **Amass**

For additional attack surface enumeration:

```bash
sudo apt install -y amass
```

Check the installed version:

```bash
amass version
```

## **4. Wordlists**

Wordlists are essential for directory brute-forcing, parameter discovery, subdomain enumeration and content discovery.

I'd recommend starting with SecLists.

```bash
sudo apt install -y seclists
```

If the package isn't available in your distribution:

```bash
sudo git clone --depth 1 \
https://github.com/danielmiessler/SecLists.git \
/opt/SecLists

sudo chmod -R a+rX /opt/SecLists
```

Repository: [SecLists on GitHub](https://github.com/danielmiessler/SecLists?utm_source=chatgpt.com)

Useful wordlists:

| Purpose                    | Wordlist                                            |
| -------------------------- | --------------------------------------------------- |
| Directory discovery        | `Discovery/Web-Content/common.txt`                  |
| Larger directory discovery | `Discovery/Web-Content/raft-medium-directories.txt` |
| API endpoint discovery     | `Discovery/Web-Content/api/`                        |
| Subdomain brute-force      | `Discovery/DNS/subdomains-top1million-5000.txt`     |
| Parameters                 | `Discovery/Web-Content/burp-parameter-names.txt`    |
| Sensitive files            | `Discovery/Web-Content/raft-medium-files.txt`       |

Typical location:

```bash
/usr/share/seclists/
```

## **5. Nuclei vulnerability templates**

Nuclei needs templates to perform its checks.

```bash
# Install community templates
nuclei -update-templates

# Update templates whenever required
nuclei -update-templates
```

Templates repository: [Nuclei Templates](https://github.com/projectdiscovery/nuclei-templates?utm_source=chatgpt.com).

## **6. Verify your installation**

Run this to check whether the primary tools are accessible:

```bash
for tool in \
    subfinder dnsx httpx naabu katana nuclei \
    tlsx alterx shuffledns uncover asnmap \
    ffuf gau waybackurls assetfinder arjun dirsearch
do
    if command -v "$tool" >/dev/null 2>&1; then
        echo "[INSTALLED] $tool"
    else
        echo "[MISSING]   $tool"
    fi
done
```

Check your Go binaries:

```bash
ls -lh "$HOME/go/bin/"
```

**Important:** ProjectDiscovery's `httpx` and Python's `httpx` library have the same executable name. Check which one your shell is executing:

```bash
which -a httpx
httpx -version
```

You want ProjectDiscovery's HTTP probing tool.

## **7. Your final reconnaissance directory structure**

I recommend maintaining a dedicated directory for each bug bounty target.

```bash
mkdir -p ~/bugbounty/{targets,wordlists,tools}
```

For every target:

```bash
mkdir -p ~/bugbounty/targets/target.com/{subdomains,urls,js,content,ports,reports}

cd ~/bugbounty/targets/target.com
```

Your working directory will look like:

```plaintext
target.com/
├── subdomains/
│   ├── all.txt
│   ├── resolved.txt
│   └── live.txt
│
├── urls/
│   ├── crawled.txt
│   ├── historical.txt
│   └── endpoints.txt
│
├── js/
│   └── js-files.txt
│
├── content/
│   ├── directories.txt
│   └── parameters.txt
│
├── ports/
│   └── open-ports.txt
│
└── reports/
    └── nuclei.jsonl
```
