# **SQLmap – Complete Practical Guide**

**SQLmap** is an open-source penetration testing tool used to automate the detection and exploitation of SQL Injection vulnerabilities in web applications.

It can identify SQL injection vulnerabilities, fingerprint database management systems (DBMS), enumerate databases and tables, extract data, and perform other database-related security tests.



Open-source

Python-based

CLI tool



## **1. Installation**

For Kali Linux:

```
sudo apt update
sudo apt install sqlmap -y
```

Verify installation:

```
sqlmap --version
```

Alternatively, install from GitHub:

```
git clone --depth 1 https://github.com/sqlmapproject/sqlmap.git
cd sqlmap
python3 sqlmap.py --version
```

## **2. Basic SQLmap syntax**

The general syntax is:

```
sqlmap -u "URL" [OPTIONS]
```

For example, in an authorized test environment:

```
sqlmap -u "http://localhost/product.php?id=1"
```

Here:

- `-u`: Specifies the target URL.
- `id=1`: Parameter that SQLmap will investigate.
- SQLmap tests whether the parameter is vulnerable to SQL injection.

## **3. Important SQLmap commands**

### **A. Basic vulnerability detection**

```
sqlmap -u "http://localhost/product.php?id=1"
```

Automatically tests the parameter for SQL injection vulnerabilities.

### **B. Increase testing level and risk**

```
sqlmap -u "http://localhost/product.php?id=1" --level=5 --risk=3
```

| Option      | Description           |
| ----------- | --------------------- |
| `--level=1` | Default testing level |
| `--level=5` | Maximum testing level |
| `--risk=1`  | Default risk          |
| `--risk=3`  | Highest risk level    |

Higher levels introduce additional tests and potentially more intrusive requests.

### **C. Identify database type**

```
sqlmap -u "http://localhost/product.php?id=1" --dbms=mysql
```

You can specify the expected DBMS:

- MySQL
- PostgreSQL
- Microsoft SQL Server
- Oracle
- SQLite

SQLmap can also fingerprint the DBMS automatically.

### **D. Enumerate databases**

```
sqlmap -u "http://localhost/product.php?id=1" --dbs
```

Lists databases accessible through the SQL injection vulnerability.

### **E. Enumerate tables**

```
sqlmap -u "http://localhost/product.php?id=1" -D database_name --tables
```

Options:

- `-D`: Specifies the database.
- `--tables`: Lists its tables.

### **F. Enumerate columns**

```
sqlmap -u "http://localhost/product.php?id=1" -D database_name -T users --columns
```

Options:

- `-T`: Specifies the table.
- `--columns`: Lists the table's columns.

### **G. Extract table data**

```
sqlmap -u "http://localhost/product.php?id=1" -D database_name -T users --dump
```

This extracts records from the specified table.

**Important:** Only perform data extraction against databases you own or have explicit authorization to test.

## **4. Testing POST requests**

SQL injection vulnerabilities aren't restricted to GET parameters. POST parameters can also be vulnerable.

Consider this request:

```
POST /login HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded

username=admin&password=test123
```

You can test it using:

```
sqlmap -u "http://localhost/login" \
--data="username=admin&password=test123"
```

SQLmap will test the POST parameters.

### **Using a Burp Suite request file**

This is particularly useful during web application penetration testing.

**Step 1:** Intercept a request using Burp Suite.

**Step 2:** Save the complete HTTP request to a file.

For example:

`request.txt`

**Step 3:** Run:

```
sqlmap -r request.txt
```

SQLmap reads the request and identifies parameters that can be tested.

You can also specify a particular parameter:

```
sqlmap -r request.txt -p username
```

`-p` specifies which parameter SQLmap should test.

## **5. SQL injection techniques**

SQLmap supports several SQL injection techniques.

| Technique           | Description                                          |
| ------------------- | ---------------------------------------------------- |
| Boolean-based blind | Determines injection through true/false responses    |
| Error-based         | Extracts information through database error messages |
| UNION-based         | Uses UNION queries to retrieve database information  |
| Stacked queries     | Executes additional SQL statements where supported   |
| Time-based blind    | Uses response delays to infer database behavior      |

You can specify techniques using:

```
--technique=BEUSTQ
```

| Character | Technique           |
| --------- | ------------------- |
| B         | Boolean-based blind |
| E         | Error-based         |
| U         | UNION query-based   |
| S         | Stacked queries     |
| T         | Time-based blind    |
| Q         | Inline queries      |

For example, to test only Boolean-based and time-based techniques:

```
sqlmap -u "http://localhost/product.php?id=1" --technique=BT
```

## **6. Authentication and session handling**

Sometimes an application requires authentication before accessing a vulnerable endpoint.

### **Cookie-based authentication**

```
sqlmap -u "http://localhost/profile.php?id=1" \
--cookie="PHPSESSID=YOUR_SESSION_VALUE"
```

### **Custom headers**

```
sqlmap -u "http://localhost/profile.php?id=1" \
--headers="Authorization: Bearer YOUR_TOKEN"
```

### **User-Agent customization**

```
--user-agent="Mozilla/5.0"
```

These options help SQLmap reproduce authenticated browser requests.

## **7. Useful additional options**

| Option               | Purpose                                          |
| -------------------- | ------------------------------------------------ |
| `--batch`            | Uses default answers without interactive prompts |
| `--flush-session`    | Clears stored session data for the target        |
| `--fresh-queries`    | Ignores cached query results                     |
| `--random-agent`     | Uses a randomly selected User-Agent              |
| `--proxy`            | Routes requests through a proxy                  |
| `--timeout=10`       | Sets HTTP request timeout                        |
| `--retries=3`        | Sets the number of retries                       |
| `-v 3`               | Sets output verbosity                            |
| `--technique=BEUSTQ` | Selects SQL injection techniques                 |
| `--tamper`           | Applies SQL payload transformation scripts       |

For example, to route requests through Burp Suite:

```
sqlmap -u "http://localhost/product.php?id=1" \
--proxy="http://127.0.0.1:8080"
```

## **8. Practical penetration testing workflow**

Here is a typical workflow for an authorized SQL injection assessment.

1. **Identify input parameters**

   Identify GET, POST, JSON, and cookie parameters.
2. **Run initial detection**
   ```
   sqlmap -u "http://localhost/item.php?id=1"
   ```
3. **Verify injection**

   Review the injection point, technique, and DBMS fingerprint.
4. **Enumerate databases**
   ```
   sqlmap -u "TARGET" --dbs
   ```
5. **Enumerate tables**
   ```
   sqlmap -u "TARGET" -D testdb --tables
   ```
6. **Document findings**

   Record the vulnerable parameter, injection technique, evidence, impact, and remediation.

## **9. SQLmap help and documentation**

Official resources:

- [SQLmap Official Website](https://sqlmap.org/?utm_source=chatgpt.com)
- [SQLmap GitHub Repository](https://github.com/sqlmapproject/sqlmap?utm_source=chatgpt.com)
- [SQLmap Usage Documentation](https://github.com/sqlmapproject/sqlmap/wiki/Usage?utm_source=chatgpt.com)

To view all available options:

```
sqlmap -hh
```

## **10. Suggested hands-on practice**

I recommend practising SQLmap against a deliberately vulnerable application such as DVWA or OWASP Juice Shop.

[SQL injection analysis | Infosec](https://images.openai.com/static-rsc-4/tFE2z3y1qY4DIwOBWO6M_97QSN1QHvSCFwhFrPc1JCadX7cGmvTURFwSkW0qcaKdHP-MWgAonr5wFJCU6PNZDgh2Z8XSgXSZ5GIxSnj7-YTOMyWdN8dx53-n_JxnN_Jf4e5-MoDw9obfcMQGYQO4YxOU8WXGy9Iz2UmcyJY4cAI?purpose=inline)

**DVWA**

Good for learning traditional SQL injection, including GET and POST parameters.

[DVWA GitHub](https://github.com/digininja/DVWA?utm_source=chatgpt.com)

[Explore Vulnerable Web Apps for Secure Coding Practice | Infosec](https://images.openai.com/static-rsc-4/QnsmaKfcvk0ssj29Uh0xspMhjxVkrOWITd7IRoPs5Jj00zdrjUmP7yquIG5hsrWPE4W40z5R4kjyMV30070slvFI_1Y4ohIbhEv6GRkob9OeDxtKg9R45x0HyVJn8_PxrplKt1kvdhz3up8KuG4uiQUDD-115MgvMYI1NKbbhM0?purpose=inline)

**OWASP Juice Shop**

Good for practising modern web application security testing.

[Juice Shop Official Website](https://owasp.org/www-project-juice-shop/?utm_source=chatgpt.com)

**My recommendation:** Since you're working on application security assessments, learn SQLmap alongside Burp Suite. Capture real application requests in Burp, export them, and use `sqlmap -r request.txt` to test the actual request structure.

This will give you much more practical experience than testing only simple GET URLs.
