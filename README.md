# Linux Mandatory Access Control with AppArmor

## Project Overview

I completed this lab as part of ITIS 4236 at the University
of North Carolina at Charlotte.

This project focused on identifying unsafe behavior in a
Flask web application and implementing AppArmor mandatory
access control to restrict dangerous shell execution in
a Linux environment.

- **Course:** ITIS 4236 - Cyber Defense
- **Project Duration:** April 15 - May 5, 2026
- **Environment:** Linux Virtual Machine
- **Category:** Cybersecurity and System Hardening

## Project Objectives

- Identify vulnerabilities in the supplied web application.
- Evaluate the security impact of root-level execution.
- Develop and enforce an AppArmor security policy.
- Validate application functionality and security restrictions.

## Cybersecurity Domains

| Domain | Project Application |
| --- | --- |
| Application Security | Vulnerability assessment and source code review |
| Endpoint Security | Linux process confinement |
| Access Control | Mandatory access control policies |
| System Hardening | Restricting dangerous application behavior |
| Security Monitoring | Kernel audit logs and denied activity analysis |

---

# Phase 1 - Application Deployment and Vulnerability Assessment

I installed and evaluated the supplied Flask application
inside a controlled virtual machine. During the source
code review, I identified a reverse shell feature that
allowed root-level command execution.

- Verified that the application service was running.
- Reviewed application routes and source code.
- Identified insecure privileged shell functionality.
- Confirmed root-level access through terminal output.

### Application Installation

![Application Installation](screenshots/phase-1/01-application-files.png)

*Figure 1 — Extracted application package containing the
Flask application, installation scripts, templates,
and supporting files.*

### Application Service Verification

![Application Service](screenshots/phase-1/02-service-status.png)

*Figure 2 — Verified that the ccd-server service was
active and running inside the Linux virtual machine.*

### Application Landing Page

![Application Landing Page](screenshots/phase-1/03-landing-page.png)

*Figure 3 — Application landing page displaying available
features and identifying that the service runs with
root privileges.*

### Image Route

![Image Route](screenshots/phase-1/04-image-route.png)

*Figure 4 — Tested the image route to verify that the
application could display its static content.*

### System Process Statistics

![Process Statistics](screenshots/phase-1/05-process-statistics.png)

*Figure 5 — Application process statistics displaying
system activity and running processes inside the VM.*

### Shell Feature Assessment

![Shell Feature](screenshots/phase-1/06-shell-feature.png)

*Figure 6 — Reviewed the application's shell-related
functionality to identify potential security risks.*

### File Upload Interface

![File Upload](screenshots/phase-1/07-file-upload-page.png)

*Figure 7 — Web application interface providing file
upload functionality.*

### Source Code Review

![Source Code Review](screenshots/phase-1/08-source-code-review.png)

*Figure 8 — Reviewed the Flask source code and identified
unsafe shell execution behavior.*

### Root-Level Access Verification

![Root Access Verification](screenshots/phase-1/09-baseline-root-access.png)

*Figure 9 — Controlled vulnerability testing confirmed
root-level command execution through the application.*

### Application Response After Testing

![Browser Response](screenshots/phase-1/10-baseline-browser-response.png)

*Figure 10 — Browser response recorded after completing
the reverse shell assessment.*

### Additional Vulnerability Analysis

![Vulnerability Analysis](screenshots/phase-1/11-baseline-source-and-logs.png)

*Figure 11 — Additional source code and service logs
reviewed during the vulnerability assessment.*

## Phase 1 Results

- Successfully deployed the supplied Flask application.
- Reviewed its available routes and functionality.
- Identified a serious security risk involving privileged
  shell execution.
- Confirmed the need for operating-system-level security
  restrictions.

The results demonstrated how running a vulnerable web
application with root privileges can increase the impact
of exploitation.

---

# Phase 2 - AppArmor Policy Development and Enforcement

I developed an AppArmor profile to restrict dangerous
application behavior while permitting resources required
for normal application operation.

- Verified AppArmor service and profile availability.
- Created a policy for the application's Python interpreter.
- Restricted execution of interactive shell binaries.
- Loaded the policy and enabled enforcement.

### AppArmor Service Verification

![AppArmor Service](screenshots/phase-2/01-apparmor-status.png)

*Figure 12 — Verified that AppArmor was active and
available to enforce security profiles inside the VM.*

### Application Behavior Review

![Application Behavior](screenshots/phase-2/02-unsafe-route-review.png)

*Figure 13 — Reviewed the unsafe application behavior
that needed to be restricted through mandatory
access control.*

### AppArmor Profile Creation and Enforcement

![AppArmor Enforcement](screenshots/phase-2/03-profile-load-enforce.png)

*Figure 14 — Created, loaded, and enabled enforcement
for the application's AppArmor security profile.*

### AppArmor Security Policy - Part 1

![AppArmor Policy Part 1](screenshots/phase-2/04-policy-part-1.png)

*Figure 15 — AppArmor policy defining access permissions
for application files, libraries, and required
system resources.*

### AppArmor Security Policy - Part 2

![AppArmor Policy Part 2](screenshots/phase-2/05-policy-part-2.png)

*Figure 16 — Explicit policy restrictions designed to
prevent execution of interactive shell binaries.*

### Allowed Application Behavior

![Allowed Application Behavior](screenshots/phase-2/06-allowed-landing-page.png)

*Figure 17 — Application landing page displayed during
allowed-behavior testing.*

### File Upload Interface Verification

![File Upload Verification](screenshots/phase-2/07-allowed-upload-page.png)

*Figure 18 — Verified that the file upload interface
remained accessible during policy testing. Complete
file transfer functionality requires further validation.*

### Process Confinement Verification

![Process Confinement](screenshots/phase-2/08-confinement-check.png)

*Figure 19 — Investigated the running Flask process
to determine whether the AppArmor profile was
actively restricting it.*

### Manual Application Launch

![Manual Application Launch](screenshots/phase-2/09-manual-launch-and-route-tests.png)

*Figure 20 — Manually launched the Flask application
under the intended AppArmor profile and reviewed
application responses.*

### Application Port Verification

![Port Verification](screenshots/phase-2/10-listening-port.png)

*Figure 21 — Application launch and listening-port
checks performed during enforcement testing.*

### AppArmor Security Audit Logs

![AppArmor Audit Logs](screenshots/phase-2/11-apparmor-audit-denials.png)

*Figure 22 — Kernel audit logs documenting AppArmor
security events and restricted application activity.*

---

## Security Testing and Validation

After implementing the AppArmor policy, I tested the
application to determine whether security restrictions
were effective while maintaining essential functionality.

- Verified the application's process confinement.
- Confirmed that the web service remained reachable.
- Recorded permission-denied errors for shell execution.
- Reviewed kernel audit logs for restricted activity.

### Initial Process Confinement Check

![Unconfined Process](screenshots/phase-2/12-initially-unconfined.png)

*Figure 23 — Identified that the existing Flask process
was initially running without AppArmor confinement.*

### Linux User and Environment Verification

![Linux User Verification](screenshots/phase-2/13-local-user-context.png)

*Figure 24 — Verified the local user identity and
application working directory during troubleshooting.*

### Blocked Shell Execution

![Blocked Shell Execution](screenshots/phase-2/14-shell-execution-denied.png)

*Figure 25 — AppArmor restricted the application's
attempt to launch an interactive shell, resulting
in a permission-denied error.*

### HTTP Response Verification

![HTTP Response](screenshots/phase-2/15-http-response.png)

*Figure 26 — HTTP 200 OK response confirmed that the
application landing page remained reachable under
AppArmor enforcement.*

## Security Testing Results

| Security Test | Result |
| --- | --- |
| Application deployment | Successful |
| Baseline root-level command execution | Vulnerability confirmed |
| AppArmor profile loading | Successful |
| Initial process confinement | Unconfined |
| Manual application confinement | Successful |
| Interactive shell execution restriction | Successful |
| HTTP response verification | 200 OK |
| File upload functionality | Partially validated |
| System process statistics route | Failed |
| Persistent systemd confinement | Requires further testing |

---

## Challenges and Troubleshooting

One of the main challenges was discovering that loading
an AppArmor profile did not automatically confine the
existing Flask process.

I manually launched the application under the intended
profile to perform enforcement testing.

The process statistics route returned an internal server
error and remains a documented limitation.

- Investigated the difference between a loaded profile
  and an actively confined process.
- Reviewed security policy permissions and restrictions.
- Examined application errors and kernel audit logs.
- Adjusted the policy to support required functionality.

### Additional Process Confinement Investigation

<img width="792" height="440" alt="Process confinement investigation" src="https://github.com/user-attachments/assets/daa1d54a-1889-4ddf-8fd0-8c774a8a390f" />

*Figure 27 — Additional terminal evidence collected
during process confinement investigation.*

### Additional AppArmor Troubleshooting

<img width="776" height="287" alt="AppArmor troubleshooting" src="https://github.com/user-attachments/assets/ca626cca-27d6-4930-a28a-a47b20d1e278" />

*Figure 28 — Additional troubleshooting evidence
collected during AppArmor policy development and testing.*

### Additional Linux Environment Verification

<img width="707" height="182" alt="Linux environment verification" src="https://github.com/user-attachments/assets/14ab4cbe-6048-4ac4-904c-5525a67da1f2" />

*Figure 29 — Additional terminal output documented
during Linux environment and application verification.*

---

## Phase 2 Results

- Developed and enforced an AppArmor security profile.
- Restricted the tested interactive shell execution.
- Maintained essential web application availability.
- Identified remaining functionality and service
  confinement limitations.

This phase demonstrated how mandatory access control
can reduce the impact of vulnerable application behavior
without completely disabling the application.

## Lessons Learned

Through this project, I developed a stronger understanding
of how operating-system-level security controls can
help contain vulnerable applications.

- Mandatory access control and discretionary access control.
- Linux application and process confinement.
- The security risks of excessive application privileges.
- The importance of validating allowed and denied behavior.
- Security policy development and troubleshooting.
- Kernel audit-log analysis.

## Future Improvements

- Run the Flask application under a non-root service account.
- Remove the vulnerable shell functionality.
- Configure persistent AppArmor confinement through systemd.
- Resolve the process statistics route error.
- Complete additional application functionality testing.
- Refine the policy using least-privilege principles.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Linux | Virtual security lab environment |
| AppArmor | Mandatory access control |
| Python | Application runtime |
| Flask | Web application framework |
| Netcat | Controlled vulnerability assessment |
| systemd | Linux service management |
| Firefox | Web application testing |
| cURL | HTTP response verification |
| ss | Network socket verification |
| dmesg | Kernel audit-log analysis |
| aa-status | AppArmor profile verification |
| aa-exec | Confined application execution |
| aa-enforce | Security policy enforcement |
| apparmor_parser | Profile loading and reloading |

## Project Conclusion

This project demonstrated the importance of mandatory
access control as part of a defense-in-depth cybersecurity
strategy.

By comparing application behavior before and after I
implementing AppArmor, I was able to demonstrate how
Linux security policies can restrict dangerous application
behavior and reduce the impact of exploitation.

Although as the AppArmor restricted the tested shell execution,
the underlying application vulnerability and remaining
configuration limitations require further remediation.

## Educational and Ethical Use

This project was completed within a controlled and
authorized virtual machine laboratory environment for cybersecurity, defensive security research, and Thread Hunters.

## Author

**Roshaan Ameer**

B.S. in Computer Science - Cybersecurity

**Portfolio:** https://roshaantiwana.com

## Copyright and License

Copyright © 2026 Roshaan Ameer. All rights reserved.

Original materials authored and owned by Roshaan Ameer
are shared for educational reference and professional
portfolio review.

Readers are encouraged to learn from the cybersecurity
concepts, implementation methods, and technical
documentation presented in this repository.

Third-party software and university materials remain
subject to their respective ownership and licensing terms.

See the [LICENSE](LICENSE) file for additional information.
