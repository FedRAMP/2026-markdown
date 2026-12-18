---
search:
  exclude: true
tags:
  - Rev5
  - Cloud Service Providers
  - Controls
---

<span class="picto">[:lucide-computer:{ .machine }](../../../../sources/index.md#agents){ .machine-source aria-label="Generated from the FedRAMP machine-readable rules. Open the source data and instructions for agents." }</span>

# Identification and Authentication (IA)

This page contains the **16** required controls and control enhancements in the Identification and Authentication (IA) family for Class B.

!!! info "Official NIST OSCAL source"
    - **Catalog version:** 5.2.0
    - **OSCAL version:** 1.2.2
    - **Catalog last modified:** May 11, 2026

## IA-02 (Identification and Authentication (Organizational Users)) { #ia-02 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

<div class="subset-applicability full-control-annual-assessment" role="group" aria-label="Annual assessment">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Must Be Assessed Annually:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Uniquely identify and authenticate organizational users and associate that unique identification with processes acting on behalf of those users.

    ---

    !!! info ""
        **FedRAMP Guidance**

        Multi-factor authentication must be phishing-resistant. In accordance with current CISA Guidance. Current CISA guidance can be found here: [https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf)

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-2)

---

## IA-02 (01) (Multi-factor Authentication to Privileged Accounts) { #ia-02-01 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

<div class="subset-applicability full-control-annual-assessment" role="group" aria-label="Annual assessment">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Must Be Assessed Annually:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Implement multi-factor authentication for access to privileged accounts.

    ---

    !!! info ""
        **FedRAMP Guidance**

        Multi-factor authentication must be phishing-resistant. In accordance with current CISA Guidance. Current CISA guidance can be found here: [https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf)

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-2-1)

---

## IA-02 (02) (Multi-factor Authentication to Non-privileged Accounts) { #ia-02-02 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

<div class="subset-applicability full-control-annual-assessment" role="group" aria-label="Annual assessment">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Must Be Assessed Annually:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Implement multi-factor authentication for access to non-privileged accounts.

    ---

    !!! info ""
        **FedRAMP Guidance**

        Multi-factor authentication must be phishing-resistant. In accordance with current CISA Guidance. Current CISA guidance can be found here: [https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf)

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-2-2)

---

## IA-02 (08) (Access to Accounts — Replay Resistant) { #ia-02-08 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

<div class="subset-applicability full-control-annual-assessment" role="group" aria-label="Annual assessment">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Must Be Assessed Annually:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Implement replay-resistant authentication mechanisms for access to [Selection: one or more of: privileged accounts; non-privileged accounts].

    ---

    !!! info ""
        **FedRAMP Parameters**

        | Parameter ID | NIST assignment | FedRAMP value |
        | --- | --- | --- |
        | `ia-02.08_odp` | one or more of: privileged accounts; non-privileged accounts | privileged accounts; non-privileged accounts |

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-2-8)

---

## IA-05 (Authenticator Management) { #ia-05 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

<div class="subset-applicability full-control-annual-assessment" role="group" aria-label="Annual assessment">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Must Be Assessed Annually:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

??? abstract "FedRAMP metadata history"
    - **2026-07-14:** Update guidance to direct users to the latest NIST Digital Identity Guidelines and remove references to specific instances of SP 800-63.

!!! quote ""
    Manage system authenticators by:
    
    - **a.** Verifying, as part of the initial authenticator distribution, the identity of the individual, group, role, service, or device receiving the authenticator;
    - **b.** Establishing initial authenticator content for any authenticators issued by the organization;
    - **c.** Ensuring that authenticators have sufficient strength of mechanism for their intended use;
    - **d.** Establishing and implementing administrative procedures for initial authenticator distribution, for lost or compromised or damaged authenticators, and for revoking authenticators;
    - **e.** Changing default authenticators prior to first use;
    - **f.** Changing or refreshing authenticators [Assignment: organization-defined time period by authenticator type] or when [Assignment: organization-defined events] occur;
    - **g.** Protecting authenticator content from unauthorized disclosure and modification;
    - **h.** Requiring individuals to take, and having devices implement, specific controls to protect authenticators; and
    - **i.** Changing authenticators for group or role accounts when membership to those accounts changes.

    ---

    !!! info ""
        === "Class B"
            Authenticators must be compliant with the most recent NIST Digital Identity Guidelines IAL, AAL, FAL level 1.

            IA-5 Guidance: FedRAMP requires that authentication assertions be encrypted when passed through third parties, such as a browser. For example, a SAML assertion can be encrypted using XML-Encryption, or an OpenID Connect ID Token can be encrypted using JSON Web Encryption (JWE).

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-5)

---

## IA-01 (Policy and Procedures) { #ia-01 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Develop, document, and disseminate to [Assignment: organization-defined personnel or roles]:
        - **1.** [Selection: one or more of: organization-level; mission/business process-level; system-level] identification and authentication policy that:
            - **(a)** Addresses purpose, scope, roles, responsibilities, management commitment, coordination among organizational entities, and compliance; and
            - **(b)** Is consistent with applicable laws, executive orders, directives, regulations, policies, standards, and guidelines; and
        - **2.** Procedures to facilitate the implementation of the identification and authentication policy and the associated identification and authentication controls;
    - **b.** Designate an [Assignment: organization-defined official] to manage the development, documentation, and dissemination of the identification and authentication policy and procedures; and
    - **c.** Review and update the current identification and authentication:
        - **1.** Policy [Assignment: organization-defined frequency] and following [Assignment: organization-defined events]; and
        - **2.** Procedures [Assignment: organization-defined frequency] and following [Assignment: organization-defined events].

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-1)

---

## IA-02 (12) (Acceptance of PIV Credentials) { #ia-02-12 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

<div class="subset-applicability full-control-annual-assessment" role="group" aria-label="Annual assessment">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Must Be Assessed Annually:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Accept and electronically verify Personal Identity Verification-compliant credentials.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-2-12)

---

## IA-04 (Identifier Management) { #ia-04 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

<div class="subset-applicability full-control-annual-assessment" role="group" aria-label="Annual assessment">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Must Be Assessed Annually:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Manage system identifiers by:
    
    - **a.** Receiving authorization from [Assignment: organization-defined personnel or roles] to assign an individual, group, role, service, or device identifier;
    - **b.** Selecting an identifier that identifies an individual, group, role, service, or device;
    - **c.** Assigning the identifier to the intended individual, group, role, service, or device; and
    - **d.** Preventing reuse of identifiers for [Assignment: organization-defined time period].

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-4)

---

## IA-05 (01) (Password-based Authentication) { #ia-05-01 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    For password-based authentication:
    
    - **(a)** Maintain a list of commonly-used, expected, or compromised passwords and update the list [Assignment: organization-defined frequency] and when organizational passwords are suspected to have been compromised directly or indirectly;
    - **(b)** Verify, when users create or update passwords, that the passwords are not found on the list of commonly-used, expected, or compromised passwords in IA-5(1)(a);
    - **(c)** Transmit passwords only over cryptographically-protected channels;
    - **(d)** Store passwords using an approved salted key derivation function, preferably using a keyed hash;
    - **(e)** Require immediate selection of a new password upon account recovery;
    - **(f)** Allow user selection of long passwords and passphrases, including spaces and all printable characters;
    - **(g)** Employ automated tools to assist the user in selecting strong password authenticators; and
    - **(h)** Enforce the following composition and complexity rules: [Assignment: organization-defined composition and complexity rules].

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-5-1)

---

## IA-06 (Authentication Feedback) { #ia-06 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Obscure feedback of authentication information during the authentication process to protect the information from possible exploitation and use by unauthorized individuals.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-6)

---

## IA-07 (Cryptographic Module Authentication) { #ia-07 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Implement mechanisms for authentication to a cryptographic module that meet the requirements of applicable laws, executive orders, directives, policies, regulations, standards, and guidelines for such authentication.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-7)

---

## IA-08 (Identification and Authentication (Non-organizational Users)) { #ia-08 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Uniquely identify and authenticate non-organizational users or processes acting on behalf of non-organizational users.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-8)

---

## IA-08 (01) (Acceptance of PIV Credentials from Other Agencies) { #ia-08-01 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Accept and electronically verify Personal Identity Verification-compliant credentials from other federal agencies.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-8-1)

---

## IA-08 (02) (Acceptance of External Authenticators) { #ia-08-02 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **(a)** Accept only external authenticators that are NIST-compliant; and
    - **(b)** Document and maintain a list of accepted external authenticators.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-8-2)

---

## IA-08 (04) (Use of Defined Profiles) { #ia-08-04 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Conform to the following profiles for identity management [Assignment: organization-defined identity management profiles].

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-8-4)

---

## IA-11 (Re-authentication) { #ia-11 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Require users to re-authenticate when [Assignment: organization-defined circumstances or situations].

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ia-11)

---
