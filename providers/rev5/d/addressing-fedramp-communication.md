---
search:
  exclude: true
tags:
  - Rev5
  - Cloud Service Providers
  - Rules
---

<span class="picto">[:lucide-computer:{ .machine }](../../../sources/index.md#agents){ .machine-source aria-label="Generated from the FedRAMP machine-readable rules. Open the source data and instructions for agents." }</span>

# Addressing FedRAMP Communication

The Addressing FedRAMP Communication rules (formerly FedRAMP Security Inbox) ensure FedRAMP can reliably contact the security and compliance staff responsible for every FedRAMP-authorized cloud service offering. These rules also set expectations for urgent communications, response time testing, and routing important messages separately from general support or customer service channels.

!!! info "Effective Date(s) & Overall Applicability for Rev5"
    - **Required** (Consolidated Rules for 2026)
    - **Obtaining Initial Certification:** 2026-01-05
    - **Maintaining Ongoing Certification:** 2026-01-05
    - **Grace Period Ends:** 2026-07-01



---


## General Provider Responsibilities {#general-provider-responsibilities}

These rules apply to providers with any type of FedRAMP Certification.

<div class="subset-applicability" role="group" aria-label="Applicability">
<span class="subset-applicability__group subset-applicability__group--types"><span class="subset-applicability__label">Type:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Rev5</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--paths"><span class="subset-applicability__label">Path:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Program</span><span class="subset-applicability__tag">Agency</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Class:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class D</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--affects"><span class="subset-applicability__label">Audience:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Providers</span></span></span>
</div>

### Maintain a FedRAMP Security Inbox

??? abstract "AFC-CSO-INB"
    **Changelog:**
    { data-search-exclude }


    - **2026-10-13:** Updated control mappings: added si-5.
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../../../definitions/#must){ data-preview } establish and maintain an email address to receive messages from FedRAMP; this inbox is a FedRAMP Security Inbox (FSI).

    ---

    !!! danger "Be careful using a personal email tied to an individual for this inbox due to the significant risk to future communications after a change in personnel!"

    ---

    _**Notes:**_

    - _Unless otherwise notified, FedRAMP will use the listed Security Email on the Marketplace for these notifications._
    - _If a provider establishes a new inbox in reaction to this guidance that is different from the Security Email then they must follow the [AFC-CSO-NOC (Notification of Changes)](#notification-of-changes){ data-preview } rules to notify FedRAMP._

    **Artifacts:**

    - Email address to receive messages from FedRAMP


    **Related SP 800-53 Controls:** [SI-05](../../../reference/controls/system-and-information-integrity.md#si-05){ data-preview }

    ---
    **Terms:** [FedRAMP Security Inbox](../../../definitions/#fedramp-security-inbox){ data-preview }
### Notification of Changes

??? abstract "AFC-CSO-NOC"
    **Changelog:**
    { data-search-exclude }


    - **2026-12-03:** Added notification method to clarify that providers who use their public security email do not need to notify FedRAMP separately from updating CDS-CSO-PUB Public Information. (more details in [this GitHub issue](https://github.com/FedRAMP/rules/issues/63))
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }


!!! warning "This FRR includes a notification requirement!"
    - Notify FedRAMP via an update: CDS-CSO-PUB (Public Information).
        - **Note:** FedRAMP will automatically update the FedRAMP Security Inbox using the information in CDS-CSO-PUB (Public Information) without any additional action needed by the provider.
    - Notify FedRAMP via form: [\[CSPs\] Security Inbox Email Change - Significant Change Notification](https://help.fedramp.gov/hc/en-us/requests/new?ticket_form_id=51829466938011).
        - **Note:** This only applies if the FedRAMP Security Inbox is not publicly listed in CDS-CSO-PUB (Public Information)! Otherwise updating CDS-CSO-PUB (Public Information) is sufficient.


!!! quote ""
    Providers [MUST](../../../definitions/#must){ data-preview } immediately notify FedRAMP of any changes to the email address for their FedRAMP Security Inbox.



    **Artifacts:**

    - Process, manual or automated, to notify FedRAMP of changes in the FedRAMP Security Inbox

    ---
    **Terms:** [FedRAMP Security Inbox](../../../definitions/#fedramp-security-inbox){ data-preview }
### Trust @fedramp.gov and @gsa.gov

??? abstract "AFC-CSO-TFG"
    **Changelog:**
    { data-search-exclude }


    - **2026-12-01:** Removed unnecessary artifact specification. (more details in [this GitHub issue](https://github.com/FedRAMP/rules/issues/61))
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../../../definitions/#must){ data-preview } treat any email originating from an @fedramp.gov or @gsa.gov email address as if it was sent from FedRAMP by default; if such a message is confirmed to originate from someone other than FedRAMP then the FedRAMP Security Inbox rules no longer apply.


    ---
    **Terms:** [FedRAMP Security Inbox](../../../definitions/#fedramp-security-inbox){ data-preview }
### Receive Email Without Disruption

??? abstract "AFC-CSO-RCV"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../../../definitions/#must){ data-preview } receive and react to email messages from FedRAMP without disruption and without requiring additional actions from FedRAMP.


    ---

    _**Note:** This requirement is intended to prevent cloud service providers from requiring FedRAMP to complete a CAPTCHA, log into a customer portal, or otherwise take service-specific actions that might prevent the security team from receiving the message._

### Complete Required Actions

??? abstract "AFC-CSO-CRA"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../../../definitions/#must){ data-preview } complete the required actions in Emergency or Emergency Test designated messages sent by FedRAMP within the timeframe included in the message.


    ---

    _**Note:** Timeframes may vary by FedRAMP Certification class._

    ---
    **Terms:** [Certification Class](../../../definitions/#certification-class){ data-preview }
### Emergency Message Routing

??? abstract "AFC-CSO-EMR"
    **Changelog:**
    { data-search-exclude }


    - **2026-12-01:** Removed unnecessary artifact specification. (more details in [this GitHub issue](https://github.com/FedRAMP/rules/issues/61))
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../../../definitions/#must){ data-preview } route Emergency designated messages sent by FedRAMP to a senior security official for their awareness.


    ---

    _**Note:** Senior security officials are determined by the provider._

### Important Message Actions

??? abstract "AFC-CSO-IMA"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [SHOULD](../../../definitions/#should){ data-preview } complete the required actions in Important designated messages sent by FedRAMP within the timeframe specified in the message.


    ---

    _**Note:** Timeframes may vary by FedRAMP Certification class._

    ---
    **Terms:** [Certification Class](../../../definitions/#certification-class){ data-preview }
### Acknowledge Receipt

??? abstract "AFC-CSO-ACK"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [SHOULD](../../../definitions/#should){ data-preview } promptly and automatically acknowledge the receipt of messages received from FedRAMP in their FedRAMP Security Inbox.


    ---
    **Terms:** [FedRAMP Security Inbox](../../../definitions/#fedramp-security-inbox){ data-preview }, [Promptly](../../../definitions/#promptly){ data-preview }
