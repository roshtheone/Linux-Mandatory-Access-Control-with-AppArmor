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

<img width="773" height="437" alt="image" src="https://github.com/user-attachments/assets/ec91e7cf-ae06-4e11-b9c8-937339baf0a5" />


*Figure 1 shows the application files that were extracted from the cyber-def-policies-main directory.
After installation, the ccd-server service was checked. The service was active and operational, indicating that the web application had started successfully.*

### Application Service Verification

<img width="780" height="297" alt="image" src="https://github.com/user-attachments/assets/8039653c-4d49-4c78-aca6-6c6489e23383" />

*Figure 2 — Verified that the ccd-server service was
active and running inside the Linux virtual machine.*

### Application Landing Page

<img width="742" height="400" alt="image" src="https://github.com/user-attachments/assets/24ae7007-3c8b-4998-b8b2-452ef5fc1e6c" />

*Figure 3 — Application landing page displaying available
features and identifying that the service runs with
root privileges.*

### Image Route

<img width="775" height="405" alt="image" src="https://github.com/user-attachments/assets/bcb6676d-9c13-4711-a3bf-d9d6a133da14" />

*Figure 4 — Tested the image route to verify that the
application could display its static content.*

### System Process Statistics

<img width="782" height="442" alt="image" src="https://github.com/user-attachments/assets/5c76316b-babb-427b-bdb1-a8f80cfaa848" />

*Figure 5 — Application process statistics displaying
system activity and running processes inside the VM.*

### Shell Feature Assessment

<img width="778" height="437" alt="image" src="https://github.com/user-attachments/assets/3c6ee566-03b7-48aa-8ffb-efe551d3f345" />

*Figure 6 — Reviewed the application's shell-related
functionality to identify potential security risks.*

### File Upload Interface

<img width="777" height="442" alt="image" src="https://github.com/user-attachments/assets/cad1427f-f71d-4fe6-906e-1c18064555f7" />

*Figure 7 — Web application interface providing file
upload functionality.*

### Source Code Review

<img width="773" height="292" alt="image" src="https://github.com/user-attachments/assets/7e3ed57c-a728-4f2f-849b-4d2205168a6f" />

*Figure 8 — Reviewed the Flask source code and identified
unsafe shell execution behavior.*

### Root-Level Access Verification

<img width="683" height="178" alt="image" src="https://github.com/user-attachments/assets/b58a0522-64d4-4767-9177-2c759224cfdc" />

*Figure 9 — Controlled vulnerability testing confirmed
root-level command execution through the application.*

### Application Response After Testing

<img width="778" height="437" alt="image" src="https://github.com/user-attachments/assets/10d72631-2bfe-4e2f-aee2-2c5aa0a44fd0" />

*Figure 10 — Browser response recorded after completing
the reverse shell assessment.*

### Additional Vulnerability Analysis

<img width="780" height="457" alt="image" src="https://github.com/user-attachments/assets/ca6460a0-1496-4e30-885e-039e076ea4c3" />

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

<img width="772" height="460" alt="image" src="https://github.com/user-attachments/assets/a5ee015a-666c-4d55-bf43-f0436951a58f" />

*Figure 12 — Verified that AppArmor was active and
available to enforce security profiles inside the VM.*

### Application Behavior Review

<img width="773" height="327" alt="image" src="https://github.com/user-attachments/assets/0b4ad31f-bd7a-4138-86d3-fb0361536887" />

*Figure 13 — Reviewed the unsafe application behavior
that needed to be restricted through mandatory
access control.*

### AppArmor Profile Creation and Enforcement

<img width="776" height="107" alt="image" src="https://github.com/user-attachments/assets/24b21e6d-5f9a-41fe-936d-75435e16fe8d" />

*Figure 14 — Created, loaded, and enabled enforcement
for the application's AppArmor security profile.*

### AppArmor Security Policy - Part 1

<img width="777" height="561" alt="image" src="https://github.com/user-attachments/assets/82f18f2d-4603-45ce-b86d-9f358bc5a813" />
<img width="625" height="492" alt="image" src="https://github.com/user-attachments/assets/43b641c5-500d-4253-bdaa-7d074b1f1638" />

*Figure 15 — AppArmor policy defining access permissions
for application files, libraries, and required
system resources.*

### AppArmor Security Policy - Part 2

<img width="610" height="366" alt="image" src="https://github.com/user-attachments/assets/20be52d4-5f8c-49ab-a086-1b3318302d09" />
*Figure 16 — Explicit policy restrictions designed to
prevent execution of interactive shell binaries.*

### Allowed Application Behavior

<img width="777" height="192" alt="image" src="https://github.com/user-attachments/assets/8444740b-0d74-41aa-a6fb-633de1a85b65" />

*Figure 17: Flask application process confinement checked using /proc/<PID>/attr/current
During testing, the running Flask process was verified using /proc/<PID>/attr/current. This was necessary because a loaded AppArmor profile does not guarantee that the active process is confined. When the service-started process was shown as unconfined, the application was manually launched with aa-exec to ensure it ran under the intended profile for enforcement testing*

### File Upload Interface Verification

<img width="778" height="172" alt="image" src="https://github.com/user-attachments/assets/ba1eb0e1-28f1-4171-aa0f-e4255c8e7952" />

*Figure 18 — Verified that the file upload interface
remained accessible during policy testing. Complete
file transfer functionality requires further validation.*

### Process Confinement Verification

<img width="721" height="347" alt="image" src="https://github.com/user-attachments/assets/9d54004f-8026-4151-a897-d5466c1ece23" />

*Figure 19: Flask application started under the AppArmor profile using aa-exec and responding to web requests*

### Manual Application Launch

<img width="1147" height="142" alt="image" src="https://github.com/user-attachments/assets/a0db78f0-5089-459c-bbb0-c89b75ee9d73" />

*Figure 20: Flask application listening on port 5000 during blocked-behavior testing*

### Application Port Verification

<img width="1442" height="552" alt="image" src="https://github.com/user-attachments/assets/ba4fcf49-913d-4535-8b23-ce7e32411c1b" />

*Figure 21: AppArmor audit log showing denied activity from the confined Flask process*

### AppArmor Security Audit Logs

<img width="1282" height="137" alt="image" src="https://github.com/user-attachments/assets/fafc7ff3-908c-4970-b904-8a8aba91aba9" />

*Figure 22 — Flask process initially shown as unconfined using /proc/<PID>/attr/current
If the output showed unconfined, the Flask process was not protected by the AppArmor profile. To fix this, the running service was stopped and the application was manually restarted using aa-exec so the Flask process would run under the intended AppArmor profile.*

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

<img width="1270" height="162" alt="image" src="https://github.com/user-attachments/assets/c7192b36-f826-4760-9439-bc10fd728d2f" />
<img width="1287" height="551" alt="image" src="https://github.com/user-attachments/assets/979311a0-5333-4c88-a316-a5a878247516" />

*Figure 23 — Identified that the existing Flask process
was initially running without AppArmor confinement.*

### Linux User and Environment Verification

<img width="887" height="502" alt="image" src="https://github.com/user-attachments/assets/dc74bf8d-a73d-4fa9-95a8-6fffbd03b78a" />

*Figure 24 — AppArmor audit log showing denied activity from the confined Flask process
The Flask application was tested after being started under the AppArmor profile. The ss command confirmed that the service was listening on port 5000, and the curl request to http://127.0.0.1:5000/ returned HTTP/1.1 200 OK. This confirmed that normal web functionality remained available while the AppArmor profile was enforced.*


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
