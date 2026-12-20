CS 305 Software Security: Artemis Financial

Portfolio artifact: Artemis Financial Practices for Secure Software Report (Project Two)

This report documents how I refactored Artemis Financial's Spring Boot web application to add a SHA-256 checksum verification step, a self signed certificate created with the Java keytool, HTTPS secure communication and secondary testing with the OWASP dependency check and a manual code review. (The keystore password in Figure 1 is hidden in this portfolio copy.)

Reflection
Who was the client and what did they need?

My client was Artemis Financial, a consulting company that builds individualized financial plans for its customers, covering savings, retirement, investments and insurance. Artemis has a public web interface and wanted to modernize its software while using current and effective security. The company asked for two things. First, it wanted a file verification step so that when its web application transfers data, clients can confirm the data was not changed by checking a checksum. Second, it wanted its application to communicate securely. My job was to take the existing code base, find its security weaknesses and refactor it to meet these requirements.

What did I do well, why does secure coding matter and what value does it add?

I did well at combining an automated scan with a careful manual review. In Project One, the OWASP dependency check found 147 unique CVEs across 11 vulnerable libraries, including four that are on the CISA Known Exploited Vulnerabilities list. My manual review added 13 findings of my own, such as an unused Bouncy Castle library that only added risk. I also tied every finding back to a specific area of security so the client could see where the real problems were. Coding securely matters because one weakness in a public financial application can expose customer data and attackers actively look for known flaws in outdated libraries. Software security adds value to a company's overall well being because it protects customer trust, helps the company meet legal requirements such as the Gramm-Leach-Bliley Act Safeguards Rule and avoids the fines, legal costs and lost customers that come with a breach. It is also much cheaper to fix a flaw during development than after an attacker finds it.

Which part of the vulnerability assessment was challenging or helpful?

The most challenging part was deciding which dependency check findings were false positives. In Module Six, I suppressed some Tomcat and Spring Framework findings because the same CVE was being reported on several jars at once and my instructor pointed out that those are real vulnerabilities that should stay visible. That feedback was one of the most helpful lessons in the course. It taught me that a security report should never look safer than the application really is, so in Project Two I left every real finding in the report and wrote a mitigation plan instead. The Vulnerability Assessment Process Flow Diagram was also helpful because it gave me a clear checklist of the seven areas of security to review.

How did I increase layers of security and how would I assess vulnerabilities in the future?

I added security one layer at a time and tested after each change. I generated a self signed certificate with the Java keytool, configured the server to use HTTPS on port 8443, added a SHA-256 checksum route using Java's built in MessageDigest class and applied safe coding habits such as restricting the route to GET requests, hiding stack traces from users and escaping output before it reaches the browser. Each layer protects something different, so if one control fails the others still protect the data. In the future I would assess vulnerabilities by running a dependency check on every build as part of a DevSecOps pipeline, checking findings against the NVD and the CISA Known Exploited Vulnerabilities list and doing a manual review based on the OWASP Secure Coding Practices. I would choose mitigations by fixing actively exploited and critical issues first, usually by upgrading the affected library and by using NIST approved algorithms such as SHA-256 and AES-256 instead of writing my own cryptography.

How did I make sure the code was functional and secure and that I did not add new vulnerabilities?

I compiled and ran the refactored application in Eclipse after every change and confirmed it started without errors on port 8443 using HTTPS. The project's test passed with Maven install and I loaded https://localhost:8443/hash in a browser to confirm the page worked over a secure connection. To prove the checksum was correct, I compared the value my program returned with the output of a separate SHA-256 tool and the two matched exactly. After refactoring, I ran the OWASP dependency check again and compared its results with the libraries the original code base already used. My changes did not add a single new dependency, so I confirmed that every remaining finding came from the original Spring Boot libraries and that my code did not introduce any new vulnerabilities.

What resources, tools or coding practices will help me in the future?

The tools I will keep using are the OWASP Dependency Check Maven plugin with an NVD API key, Eclipse with Maven, the Java keytool for certificates and Java's MessageDigest class for hashing. The resources that helped most were the OWASP Secure Coding Practices Quick Reference Guide, NIST's standards for hashing and encryption (FIPS 180-4 and FIPS 197), Oracle's Java security algorithm names and the book Iron-Clad Java. The coding practices I want to keep are using standard cryptography libraries, validating and escaping data, handling errors without revealing internal details, keeping dependencies up to date, never committing secrets such as passwords or API keys and retesting after every change.

What could I show future employers?

I could show employers this Practices for Secure Software Report along with the refactored code, because together they show that I can recommend and justify an encryption approach, generate and use certificates, implement a working SHA-256 checksum, configure HTTPS and test code with both static analysis and manual review. I could also show my Project One vulnerability assessment report to show that I can read a dependency check report, rank vulnerabilities by risk and explain them clearly to a client who is not technical. Together, these projects show that I treat security as part of the whole development process instead of something added at the end.
