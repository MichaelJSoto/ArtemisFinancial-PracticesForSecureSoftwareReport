# ArtemisFinancial-PracticesForSecureSoftwareReport
Repository created for CS-305 Software Security course containing a completed Artemis Financial Practices for Secure Software Report

# CS 305 Software Security Portfolio

## Artemis Financial — Practices for Secure Software Report

---

### Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

Artemis Financial is a consulting company that develops individualized financial plans for its customers, covering savings, retirement, investments, and insurance. They wanted to modernize their operations and improve the security of their public-facing web application. Specifically, they came to us at Global Rain because they needed a file verification step added to their web application to ensure secure communications. When data gets transferred through the application, they needed a way to verify that the data hasn't been tampered with — basically a checksum. My job was to take their existing software and add secure communication mechanisms, including implementing a cryptographic hash algorithm and converting their application from HTTP to HTTPS.

### What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?

I think one of the things I did well was being thorough in my approach. Rather than just fixing one thing, I looked at the application as a whole and addressed multiple layers of security. I implemented SHA-256 for checksum verification, generated a self-signed SSL certificate to enable HTTPS, and then ran static testing with the OWASP Dependency-Check tool to make sure I wasn't introducing new vulnerabilities in the process. I also made sure my code followed secure coding practices, like proper exception handling that doesn't leak sensitive information.

Coding securely is important because vulnerabilities in software can lead to data breaches, financial loss, and damage to a company's reputation. For a company like Artemis Financial that handles sensitive financial data with elements such as retirement plans, investment details, and insurance information — a security breach could be devastating. Beyond just protecting data, software security adds value to a company by building trust with customers, ensuring compliance with regulations like PCI DSS (which is relevant to financial data), and avoiding the potentially massive costs associated with a breach. It's a lot cheaper to build security in from the start than to deal with the fallout from a vulnerability that gets exploited.

### Which part of the vulnerability assessment was challenging or helpful to you?

The dependency-check process was both challenging and helpful. Running the OWASP Dependency-Check tool and interpreting the results taught me a lot about how third-party libraries can introduce vulnerabilities into an application even when your own code is solid. It was a good reminder that security isn't just about the code you write, it's also about the code you import. On the challenging side, working with the SSL certificate generation through the Java Keytool was something I hadn't done before. Getting the keytool command right in the Windows Command Prompt and then making sure the certificate was properly configured in the Spring Boot application.properties file took some careful attention to detail. But working through those steps was really valuable because now I feel much more comfortable with that process.

### How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I increased layers of security in several ways. First, I implemented SHA-256 checksum verification using Java's MessageDigest API, which gives the application data integrity checking. If data gets altered during transmission, the checksum will reveal it. Second, I converted the application from HTTP to HTTPS by generating a self-signed SSL certificate and configuring the server to use it, which encrypts all communication between the client's browser and the server. Third, I ran the OWASP Dependency-Check tool to perform static analysis and identify vulnerabilities in third-party libraries. These layers work together: the hash verifies data integrity, the HTTPS encrypts the communication channel, and the certificate helps authenticate the server.

In the future, I would continue using tools like the OWASP Dependency-Check for static analysis of dependencies, and I would also look into additional tools like static application security testing (SAST) scanners for analyzing source code. The vulnerability assessment process flow diagram from the course was really helpful as a framework for thinking about where vulnerabilities might exist, and I'd use that kind of structured approach to decide which mitigation techniques make the most sense for a given application.

### How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

I used a combination of functional testing and security testing. For functional testing, I compiled and ran the refactored code in Eclipse to make sure there were no syntax errors or runtime issues. I verified that the application started up correctly, that the HTTPS connection worked by navigating to https://localhost:8443/hash in a browser, and that the SHA-256 checksum was being generated and displayed properly with my name and a unique data string.

To check for new vulnerabilities, I ran the OWASP Dependency-Check tool after refactoring and compared the results. I made sure that my changes didn't introduce any new vulnerabilities. This was especially important because adding or updating dependencies could easily bring in known security issues. I also manually reviewed the code to look for common security problems like improper exception handling or unencrypted endpoints. The fact that my implementation used only Java's built-in MessageDigest class for SHA-256 (no new external dependencies) helped minimize the risk of introducing new vulnerabilities.

### What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

Several resources and tools stood out as particularly useful. The Java Keytool utility for certificate generation is something I'll definitely use again as understanding how to create and manage certificates is a fundamental skill for any developer working on secure applications. The OWASP Dependency-Check Maven plugin was valuable for automated vulnerability scanning of third-party libraries, and it's something I could easily integrate into any Maven-based project going forward. Java's built-in security libraries, particularly the MessageDigest class for hashing and the security features in Spring Boot for SSL/TLS configuration, were straightforward to use and well-documented.

In terms of coding practices, I learned the importance of a layered security approach — not relying on any single security measure but combining multiple techniques like hashing, encryption, and secure communication protocols. I also got better at reading and interpreting vulnerability reports, which is a skill that translates to any development environment.

### What might you show future employers from this assignment?

I would show future employers the Practices for Secure Software Report from this project. It demonstrates several key skills: the ability to evaluate and select appropriate cryptographic algorithms (SHA-256 for the specific use case), hands-on experience implementing security features in a real application (hash generation, SSL certificate creation, HTTPS configuration), knowledge of security testing tools and practices (OWASP Dependency-Check, manual code review), and the ability to document technical work clearly. The report shows that I can take a client's security requirements, translate them into a technical plan, implement that plan, and verify that the result is both functional and secure. It also shows that I understand security as a multi-layered concern rather than a single checkbox, which I think is an important perspective for any developer working in the industry.
