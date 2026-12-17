# CS-305 Software Security

## Artemis Financial – Practices for Secure Software

This repository contains my completed Project Two report for the CS-305 Software Security course at Southern New Hampshire University.

## Project Artifact

[Artemis Financial – Practices for Secure Software Report](Artemis-Financial-Security-Report.docx)

This report documents the security improvements I made to the Artemis Financial application, the testing I performed, and my recommendations for improving the security of the application in the future.

## Project Overview

Artemis Financial is a financial consulting company that helps its clients develop personalized financial plans. Since the company handles sensitive financial information, it needed to improve the security of its software application. The main goal of this project was to implement checksum verification and secure communication while making sure the application continued to work as expected.

## Vulnerability Assessment and Secure Coding

During the vulnerability assessment, I focused on reviewing the existing code, configuration files, and dependencies before making changes to the application. One thing I learned during this course is that just because an application works correctly does not necessarily mean it is secure. Following secure coding practices helps companies protect sensitive information, maintain customer trust, and reduce the risks and costs associated with security breaches.

## Challenges and Learning Experience

One of the most challenging parts of this project was working with OWASP Dependency-Check. I had some difficulties getting the tool to run correctly, but after troubleshooting, I was able to complete the analysis. This experience helped me better understand how security vulnerabilities can also come from the third-party libraries and dependencies we use in our applications.

## Security Improvements

I implemented several layers of security to improve the application:

- SHA-256 checksum verification to help verify data integrity.
- HTTPS using a self-signed certificate to protect communication between the client and server.
- An environment variable to store the keystore password outside the source code.
- Existing library methods instead of creating unnecessary custom implementations.

Each of these improvements serves a different purpose. For future projects, I plan to continue using vulnerability scanning tools, manual code reviews, and resources such as the National Vulnerability Database to better understand identified vulnerabilities and determine how to address them.

## Functionality and Security Testing

After refactoring the application, I manually reviewed the code and tested the checksum endpoint through both HTTP and HTTPS to verify that the results remained consistent.

I also performed a second dependency scan using OWASP Dependency-Check and compared the results with the initial scan. Both scans identified 254 vulnerability findings, which showed that the changes I made did not increase the number of detected dependency vulnerabilities. However, the existing vulnerabilities would still need to be addressed before deploying the application to a production environment.

## Tools and Coding Practices

Throughout this project, I gained experience using the following technologies and tools:

- Java
- Spring Boot
- Maven
- OWASP Dependency-Check
- Java Keytool
- SHA-256
- HTTPS
- PKCS12 Keystore

Some of the most useful practices I learned were protecting credentials, using established cryptographic algorithms, reviewing third-party dependencies, and testing applications after making changes. These are practices I plan to continue using in future assignments and personal software development projects.

## Skills Demonstrated

This project allowed me to develop and practice several skills related to secure software development:

- Vulnerability assessment and dependency analysis.
- Java application refactoring.
- Cryptographic hashing and checksum verification.
- Certificate generation and HTTPS configuration.
- Secure credential management.
- Functional and security testing.
- Technical troubleshooting and documentation.

Although I still have a lot to learn about software security, this project helped me understand the importance of considering security throughout the software development process rather than only addressing it when a problem occurs.

## Author

Edwin Cazares

B.S. Computer Science – Software Engineering

Southern New Hampshire University
