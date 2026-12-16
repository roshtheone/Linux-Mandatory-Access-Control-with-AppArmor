
# Linux Mandatory Access Control with AppArmor

## Project Overview

I completed this lab as part of ITIS 4236 at the
University of North Carolina at Charlotte.

This project focused on identifying unsafe behavior
in a Flask web application and implementing
AppArmor mandatory access control to restrict
dangerous shell execution in a Linux environment.

- Course: ITIS 4236 - Cyber Defense 
- 15 April to 5th May 2026
- Environment: Linux Virtual Machine
- Category: Cybersecurity and System Hardening

## Project Objectives

- Identify vulnerabilities in the supplied web application.
- Evaluate the security impact of root-level execution.
- Develop and enforce an AppArmor security policy.
- Validate application functionality and security restrictions.

## Phase 1 - Application Deployment and Vulnerability Assessment

I installed and evaluated the supplied Flask application
inside a controlled virtual machine. During the source
code review, I identified a reverse shell feature that
allowed root-level command execution.

- Verified that the application service was running.
- Reviewed application routes and source code.
- Identified insecure privileged shell functionality.
- Confirmed root-level access through terminal output.

![Root Access Verification]
<img width="777" height="435" alt="image" src="https://github.com/user-attachments/assets/30ab8cce-7569-4225-b143-7caee3362349" />


## Phase 2 - AppArmor Policy Development

I developed an AppArmor profile to restrict dangerous
application behavior while permitting resources required
for normal application operation.

- Verified AppArmor service and profile availability.
- Created a policy for the application's Python interpreter.
- Restricted execution of interactive shell binaries.
- Loaded the policy and enabled enforcement.

![AppArmor Policy]
<img width="777" height="298" alt="image" src="https://github.com/user-attachments/assets/4bb5ef2a-3200-45a2-8741-269526006149" />


## Security Testing and Validation

- Verified the application's process confinement.
- Confirmed that the web service remained reachable.
- Recorded permission-denied errors for shell execution.
- Reviewed kernel audit logs for restricted activity.

![Blocked Shell Execution]
<img width="780" height="405" alt="image" src="https://github.com/user-attachments/assets/eeb41149-b5f0-425d-97e5-5c2af98dc4a6" />


![HTTP Response]
<img width="781" height="392" alt="image" src="https://github.com/user-attachments/assets/c83b5c4e-17c9-4db5-99bf-a2928ce2852f" />


## Challenges and Troubleshooting

One of the main challenges was discovering that loading
an AppArmor profile did not automatically confine the
existing Flask process.

I manually launched the application under the intended
profile to perform enforcement testing.

The process statistics route returned an internal server
error and remains a documented limitation.

![Process Confinement]

<img width="792" height="440" alt="image" src="https://github.com/user-attachments/assets/daa1d54a-1889-4ddf-8fd0-8c774a8a390f" />

<img width="776" height="287" alt="image" src="https://github.com/user-attachments/assets/ca626cca-27d6-4930-a28a-a47b20d1e278" />
<img width="707" height="182" alt="image" src="https://github.com/user-attachments/assets/14ab4cbe-6048-4ac4-904c-5525a67da1f2" />

## Author

**Roshaan Ameer**

B.S. Computer Science - Cybersecurity Engineer of Security

University of North Carolina at Charlotte

Portfolio: https://roshaantiwana.com

## Copyright and License

Copyright © 2026 Roshaan Ameer. All rights reserved.

Original materials are shared for educational reference
and professional portfolio review.

See the LICENSE file for additional information.
