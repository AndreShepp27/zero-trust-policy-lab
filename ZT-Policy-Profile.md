# Zero Trust Policy Profile  
Golden State Water Treatment Facility

## 1. ZTA Component Definitions

**Policy Engine (PE)**  
The Policy Engine is the decision-making component of the Zero Trust Architecture. It evaluates security signals such as user identity, device status, and network location to determine whether access to a resource should be allowed or denied. The PE acts as the “brain” of the system by analyzing risk and enforcing security policies before any access is granted.

**Policy Administrator (PA)**  
The Policy Administrator receives the decision from the Policy Engine and carries out the required action. It establishes or terminates the user’s session and communicates the access decision to the enforcement point. The PA acts like a manager that applies the decision made by the Policy Engine.

**Policy Enforcement Point (PEP)**  
The Policy Enforcement Point is the component that actually allows or blocks access to the protected resource. It sits between the user and the system and enforces the decision provided by the Policy Administrator. The PEP acts as the gatekeeper that controls access to the HR PII database.

---

## 2. Core Principle Application – Verify Explicitly

The Zero Trust principle applied in this scenario is **Verify Explicitly**. This means that every access request must be evaluated using multiple security signals before permission is granted.

When a user attempts to access the HR Employee PII database, the Policy Engine evaluates the request by checking the user’s identity, device posture, and network context. For example, the PE verifies that the user is an authorized HR employee using multi-factor authentication, confirms that the device is company-managed and up to date with security patches, and checks that the connection is coming from a trusted network or VPN.

If all conditions meet the policy requirements, the Policy Engine approves the request. If any condition fails, the PE denies access. This ensures that access is granted only after full verification, reducing the risk of unauthorized exposure of sensitive employee data.

---

## 3. Simplified Policy Table

| Policy Requirement (Signal) | Condition to be Met by User | Action if Condition is Met |
|---|---|---|
| User Identity | User is authenticated with MFA and has an HR role | Grant Access |
| Device Posture | Device is company-managed, encrypted, and fully patched | Grant Access |
| Network Context | Connection originates from the corporate network or secure VPN | Grant Access |

---

## 4. Submission Details

# Git Repository Metadata

Filename: ZT-Policy-Profile.md  
Commit Message: Add Zero Trust Policy Profile for HR PII database  
GitHub URL: https://github.com/AndreShepp27/zero-trust-policy-lab
