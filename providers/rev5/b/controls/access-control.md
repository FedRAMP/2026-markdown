---
search:
  exclude: true
tags:
  - Rev5
  - Cloud Service Providers
  - Controls
---

<span class="picto">[:lucide-computer:{ .machine }](../../../../sources/index.md#agents){ .machine-source aria-label="Generated from the FedRAMP machine-readable rules. Open the source data and instructions for agents." }</span>

# Access Control (AC)

This page contains the **11** required controls and control enhancements in the Access Control (AC) family for Class B.

!!! info "Official NIST OSCAL source"
    - **Catalog version:** 5.2.0
    - **OSCAL version:** 1.2.2
    - **Catalog last modified:** May 11, 2026

## AC-20 (Use of External Systems) { #ac-20 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** [Selection: one or more of: establish; identify], consistent with the trust relationships established with other organizations owning, operating, and/or maintaining external systems, allowing authorized individuals to:
        - **1.** Access the system from external systems; and
        - **2.** Process, store, or transmit organization-controlled information using external systems; or
    - **b.** Prohibit the use of [Assignment: organization-defined prohibited types of external systems].

    ---

    !!! info ""
        **FedRAMP Guidance**

        The interrelated controls of AC-20, CA-3, and SA-9 should be differentiated as follows:

        AC-20 describes system access to and from external systems.

        CA-3 describes documentation of an agreement between the respective system owners when data is exchanged between the CSO and an external system.

        SA-9 describes the responsibilities of external system owners. These responsibilities would typically be captured in the agreement required by CA-3.

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-20)

---

## AC-01 (Policy and Procedures) { #ac-01 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Develop, document, and disseminate to [Assignment: organization-defined personnel or roles]:
        - **1.** [Selection: one or more of: organization-level; mission/business process-level; system-level] access control policy that:
            - **(a)** Addresses purpose, scope, roles, responsibilities, management commitment, coordination among organizational entities, and compliance; and
            - **(b)** Is consistent with applicable laws, executive orders, directives, regulations, policies, standards, and guidelines; and
        - **2.** Procedures to facilitate the implementation of the access control policy and the associated access controls;
    - **b.** Designate an [Assignment: organization-defined official] to manage the development, documentation, and dissemination of the access control policy and procedures; and
    - **c.** Review and update the current access control:
        - **1.** Policy [Assignment: organization-defined frequency] and following [Assignment: organization-defined events]; and
        - **2.** Procedures [Assignment: organization-defined frequency] and following [Assignment: organization-defined events].

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-1)

---

## AC-02 (Account Management) { #ac-02 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

<div class="subset-applicability full-control-annual-assessment" role="group" aria-label="Annual assessment">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Must Be Assessed Annually:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Define and document the types of accounts allowed and specifically prohibited for use within the system;
    - **b.** Assign account managers;
    - **c.** Require [Assignment: organization-defined prerequisites and criteria] for group and role membership;
    - **d.** Specify:
        - **1.** Authorized users of the system;
        - **2.** Group and role membership; and
        - **3.** Access authorizations (i.e., privileges) and [Assignment: organization-defined attributes (as required)] for each account;
    - **e.** Require approvals by [Assignment: organization-defined personnel or roles] for requests to create accounts;
    - **f.** Create, enable, modify, disable, and remove accounts in accordance with [Assignment: organization-defined policy, procedures, prerequisites, and criteria];
    - **g.** Monitor the use of accounts;
    - **h.** Notify account managers and [Assignment: organization-defined personnel or roles] within:
        - **1.** [Assignment: organization-defined time period] when accounts are no longer required;
        - **2.** [Assignment: organization-defined time period] when users are terminated or transferred; and
        - **3.** [Assignment: organization-defined time period] when system usage or need-to-know changes for an individual;
    - **i.** Authorize access to the system based on:
        - **1.** A valid access authorization;
        - **2.** Intended system usage; and
        - **3.** [Assignment: organization-defined attributes (as required)];
    - **j.** Review accounts for compliance with account management requirements [Assignment: organization-defined frequency];
    - **k.** Establish and implement a process for changing shared or group account authenticators (if deployed) when individuals are removed from the group; and
    - **l.** Align account management processes with personnel termination and transfer processes.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-2)

---

## AC-03 (Access Enforcement) { #ac-03 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

<div class="subset-applicability full-control-annual-assessment" role="group" aria-label="Annual assessment">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Must Be Assessed Annually:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    Enforce approved authorizations for logical access to information and system resources in accordance with applicable access control policies.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-3)

---

## AC-07 (Unsuccessful Logon Attempts) { #ac-07 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Enforce a limit of [Assignment: organization-defined number] consecutive invalid logon attempts by a user during a [Assignment: organization-defined time period]; and
    - **b.** Automatically [Selection: one or more of: lock the account or node for; lock the account or node until released by an administrator; delay next logon prompt per; notify system administrator; take other] when the maximum number of unsuccessful attempts is exceeded.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-7)

---

## AC-08 (System Use Notification) { #ac-08 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Display [Assignment: organization-defined system use notification] to users before granting access to the system that provides privacy and security notices consistent with applicable laws, executive orders, directives, regulations, policies, standards, and guidelines and state that:
        - **1.** Users are accessing a U.S. Government system;
        - **2.** System usage may be monitored, recorded, and subject to audit;
        - **3.** Unauthorized use of the system is prohibited and subject to criminal and civil penalties; and
        - **4.** Use of the system indicates consent to monitoring and recording;
    - **b.** Retain the notification message or banner on the screen until users acknowledge the usage conditions and take explicit actions to log on to or further access the system; and
    - **c.** For publicly accessible systems:
        - **1.** Display system use information [Assignment: organization-defined conditions], before granting further access to the publicly accessible system;
        - **2.** Display references, if any, to monitoring, recording, or auditing that are consistent with privacy accommodations for such systems that generally prohibit those activities; and
        - **3.** Include a description of the authorized uses of the system.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-8)

---

## AC-14 (Permitted Actions Without Identification or Authentication) { #ac-14 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Identify [Assignment: organization-defined user actions] that can be performed on the system without identification or authentication consistent with organizational mission and business functions; and
    - **b.** Document and provide supporting rationale in the security plan for the system, user actions not requiring identification or authentication.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-14)

---

## AC-17 (Remote Access) { #ac-17 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Establish and document usage restrictions, configuration/connection requirements, and implementation guidance for each type of remote access allowed; and
    - **b.** Authorize each type of remote access to the system prior to allowing such connections.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-17)

---

## AC-18 (Wireless Access) { #ac-18 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Establish configuration requirements, connection requirements, and implementation guidance for each type of wireless access; and
    - **b.** Authorize each type of wireless access to the system prior to allowing such connections.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-18)

---

## AC-19 (Access Control for Mobile Devices) { #ac-19 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Establish configuration requirements, connection requirements, and implementation guidance for organization-controlled mobile devices, to include when such devices are outside of controlled areas; and
    - **b.** Authorize the connection of mobile devices to organizational systems.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-19)

---

## AC-22 (Publicly Accessible Content) { #ac-22 }

<div class="subset-applicability full-control-baselines" role="group" aria-label="FedRAMP Rev5 baseline applicability">
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">FedRAMP Rev5 Baselines:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span></span></span>
</div>

!!! quote ""
    - **a.** Designate individuals authorized to make information publicly accessible;
    - **b.** Train authorized individuals to ensure that publicly accessible information does not contain nonpublic information;
    - **c.** Review the proposed content of information prior to posting onto the publicly accessible system to ensure that nonpublic information is not included; and
    - **d.** Review the content on the publicly accessible system for nonpublic information [Assignment: organization-defined frequency] and remove such information, if discovered.

    ---

    _This control does not have additional FedRAMP guidance or FedRAMP-assigned parameter values._

    ---

    **External Link for Additional Information:** [myctrl.tools](https://myctrl.tools/frameworks/nist-800-53-r5/ac-22)

---
