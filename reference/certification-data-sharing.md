---
tags:
  - 20x
  - Rev5
  - Cloud Service Providers
  - Rules
---

<span class="picto">[:lucide-computer:{ .machine }](../sources/index.md#agents){ .machine-source aria-label="Generated from the FedRAMP machine-readable rules. Open the source data and instructions for agents." }</span>

# Certification Data Sharing

The Certification Data Sharing rules allow providers to store and share FedRAMP Certification Data through the platform they choose as long as it follows FedRAMP rules for access, accuracy, and transparency. This helps customers and the public review consistent, current security and compliance information while recognizing that the information usually remains the provider's intellectual property and is not federal information.

**Subsets**

- [General Provider Responsibilities](#general-provider-responsibilities)
- [FedRAMP-Compatible Trust Centers](#fedramp-compatible-trust-centers)
- [Using a Trust Center](#using-a-trust-center)
- [Rev5-Specific Provider Responsibilities](#rev5-specific-provider-responsibilities)

!!! info "Effective Date(s) & Overall Applicability for 20x"
    - **Required** (Consolidated Rules for 2026)
    - **Optional Adoption Allowed:** 2026-07-04
    - **Obtaining Initial Certification:** 2026-07-04
    - **Maintaining Ongoing Certification:** 2027-01-01
    - **Grace Period Ends:** On the first FedRAMP independent assessment started after 2027-01-01

!!! info "Effective Date(s) & Overall Applicability for Rev5"
    - **Required** (Consolidated Rules for 2026)
    - **Optional Adoption Allowed:** 2026-07-04
    - **Obtaining Initial Certification:** 2027-01-01
    - **Maintaining Ongoing Certification:** 2027-08-01
    - **Grace Period Ends:** 2028-02-01



---


## General Provider Responsibilities {#general-provider-responsibilities}

These rules apply to providers for FedRAMP Certifications of any type.

<div class="subset-applicability" role="group" aria-label="Applicability">
<span class="subset-applicability__group subset-applicability__group--types"><span class="subset-applicability__label">Type:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">20x</span><span class="subset-applicability__tag">Rev5</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--paths"><span class="subset-applicability__label">Path:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Program</span><span class="subset-applicability__tag">Agency</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Class:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class A</span><span class="subset-applicability__tag">Class B</span><span class="subset-applicability__tag">Class C</span><span class="subset-applicability__tag">Class D</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--affects"><span class="subset-applicability__label">Audience:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Providers</span></span></span>
</div>

### Public Information

??? abstract "CDS-CSO-PUB"
    **Changelog:**
    { data-search-exclude }


    - **2026-12-01:** Added a Class A variant. (more details in [this GitHub issue](https://github.com/FedRAMP/rules/issues/59))
    { data-search-exclude }


    - **2026-10-05:** Clarified that logo link must be a viewable web image. Added note recommending the involvement of web-based application engineers.
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    === "Class A"
        **Related JSON Schema:** [FedRAMP Certification Package Overview (FRC-CSO-PKG)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json)

        Providers [MUST](../definitions/#must){ data-preview } publicly share up-to-date information about the cloud service offering in both human-readable and JSON formats, including at least the following information that is available and applicable:

        1. FedRAMP ID
        1. Service Model
        1. Deployment Model
        1. Business Category
        1. UEI Number
        1. Sales Contact Information
        1. Security Contact Information
        1. Product Website Link
        1. Link to Product Logo (must be a valid image link, properly named, that will display in a browser without processing - transparent PNG preferred)
        1. Overall Service Description
        1. Detailed list of specific services and their security categories (see [CDS-CSO-SVC (Public Service List)](#public-service-list){ data-preview })
        1. Overview of documentation supplied by the provider for the cloud service offering
        1. Link to Trust Center landing page that includes instructions on accessing information in the trust center
        1. Next Ongoing Certification Report date (see [CCM-OCR-NRD (Next Report Date)](collaborative-continuous-monitoring.md#next-report-date){ data-preview })

        ---

        _**Notes:**_

        - _Generally, this information should be available on a public webpage or publicly shared in a FedRAMP-compatible trust center._
        - _The JSON data for this rule will be consumed by FedRAMP and agency GRC tools using automation with web-based tools. Do not expect FedRAMP or your customers to download this data directly, it should be accessible for common web frameworks. FedRAMP strongly recommends that application engineering experts be involved in making public JSON data and the related information available in a way that can work with web-based applications._
        **Artifacts:**

        - URL to the human-readable data.
        - URL to the machine-readable data.

    === "Class B"
        **Related JSON Schema:** [FedRAMP Certification Package Overview (FRC-CSO-PKG)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json)

        Providers [MUST](../definitions/#must){ data-preview } publicly share up-to-date information about the cloud service offering in both human-readable and JSON formats, including at least the following information that is available and applicable:

        1. FedRAMP ID
        1. Service Model
        1. Deployment Model
        1. Business Category
        1. UEI Number
        1. Sales Contact Information
        1. Security Contact Information
        1. Product Website Link
        1. Link to Product Logo (must be a valid image link, properly named, that will display in a browser without processing - transparent PNG preferred)
        1. Overall Service Description
        1. Detailed list of specific services and their security categories (see [CDS-CSO-SVC (Public Service List)](#public-service-list){ data-preview })
        1. Overview of documentation supplied by the provider for the cloud service offering
        1. Link to Trust Center landing page that includes instructions on accessing information in the trust center
        1. Next Ongoing Certification Report date (see [CCM-OCR-NRD (Next Report Date)](collaborative-continuous-monitoring.md#next-report-date){ data-preview })
        1. Link to Secure Configuration Guidance
        1. Current FedRAMP Recognized independent assessment service

        ---

        _**Notes:**_

        - _Generally, this information should be available on a public webpage or publicly shared in a FedRAMP-compatible trust center._
        - _The JSON data for this rule will be consumed by FedRAMP and agency GRC tools using automation with web-based tools. Do not expect FedRAMP or your customers to download this data directly, it should be accessible for common web frameworks. FedRAMP strongly recommends that application engineering experts be involved in making public JSON data and the related information available in a way that can work with web-based applications._
        **Artifacts:**

        - URL to the human-readable data.
        - URL to the machine-readable data.

    === "Class C"
        **Related JSON Schema:** [FedRAMP Certification Package Overview (FRC-CSO-PKG)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json)

        Providers [MUST](../definitions/#must){ data-preview } publicly share up-to-date information about the cloud service offering in both human-readable and JSON formats, including at least the following information that is available and applicable:

        1. FedRAMP ID
        1. Service Model
        1. Deployment Model
        1. Business Category
        1. UEI Number
        1. Sales Contact Information
        1. Security Contact Information
        1. Product Website Link
        1. Link to Product Logo (must be a valid image link, properly named, that will display in a browser without processing - transparent PNG preferred)
        1. Overall Service Description
        1. Detailed list of specific services and their security categories (see [CDS-CSO-SVC (Public Service List)](#public-service-list){ data-preview })
        1. Overview of documentation supplied by the provider for the cloud service offering
        1. Link to Trust Center landing page that includes instructions on accessing information in the trust center
        1. Next Ongoing Certification Report date (see [CCM-OCR-NRD (Next Report Date)](collaborative-continuous-monitoring.md#next-report-date){ data-preview })
        1. Link to Secure Configuration Guidance
        1. Current FedRAMP Recognized independent assessment service

        ---

        _**Notes:**_

        - _Generally, this information should be available on a public webpage or publicly shared in a FedRAMP-compatible trust center._
        - _The JSON data for this rule will be consumed by FedRAMP and agency GRC tools using automation with web-based tools. Do not expect FedRAMP or your customers to download this data directly, it should be accessible for common web frameworks. FedRAMP strongly recommends that application engineering experts be involved in making public JSON data and the related information available in a way that can work with web-based applications._
        **Artifacts:**

        - URL to the human-readable data.
        - URL to the machine-readable data.

    === "Class D"
        **Related JSON Schema:** [FedRAMP Certification Package Overview (FRC-CSO-PKG)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json)

        Providers [MUST](../definitions/#must){ data-preview } publicly share up-to-date information about the cloud service offering in both human-readable and JSON formats, including at least the following information that is available and applicable:

        1. FedRAMP ID
        1. Service Model
        1. Deployment Model
        1. Business Category
        1. UEI Number
        1. Sales Contact Information
        1. Security Contact Information
        1. Product Website Link
        1. Link to Product Logo (must be a valid image link, properly named, that will display in a browser without processing - transparent PNG preferred)
        1. Overall Service Description
        1. Detailed list of specific services and their security categories (see [CDS-CSO-SVC (Public Service List)](#public-service-list){ data-preview })
        1. Overview of documentation supplied by the provider for the cloud service offering
        1. Link to Trust Center landing page that includes instructions on accessing information in the trust center
        1. Next Ongoing Certification Report date (see [CCM-OCR-NRD (Next Report Date)](collaborative-continuous-monitoring.md#next-report-date){ data-preview })
        1. Link to Secure Configuration Guidance
        1. Current FedRAMP Recognized independent assessment service

        ---

        _**Notes:**_

        - _Generally, this information should be available on a public webpage or publicly shared in a FedRAMP-compatible trust center._
        - _The JSON data for this rule will be consumed by FedRAMP and agency GRC tools using automation with web-based tools. Do not expect FedRAMP or your customers to download this data directly, it should be accessible for common web frameworks. FedRAMP strongly recommends that application engineering experts be involved in making public JSON data and the related information available in a way that can work with web-based applications._
        **Artifacts:**

        - URL to the human-readable data.
        - URL to the machine-readable data.


    ---
    **Terms:** [Cloud Service Offering](../definitions/#cloud-service-offering){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
### Public Service List

??? abstract "CDS-CSO-SVC"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }



!!! schema "Related JSON Schema: [FedRAMP Certification Package Overview (FRC-CSO-PKG)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json)"


!!! quote ""
    Providers [MUST](../definitions/#must){ data-preview } publicly share a detailed list of specific services and their security categories that are included in the cloud service offering using clear feature or service names that align with standard public marketing materials; this list [MUST](../definitions/#must){ data-preview } be complete enough for a potential customer to determine which services are and are not included in the FedRAMP Minimum Assessment Scope without requesting access to underlying FedRAMP Certification Data.



    **Artifacts:**

    - URL to the human-readable data.
    - URL to the machine-readable data (if applicable).

    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Cloud Service Offering](../definitions/#cloud-service-offering){ data-preview }, [Minimum Assessment Scope](../definitions/#minimum-assessment-scope){ data-preview }, [Security Category](../definitions/#security-category){ data-preview }
### Always Include FedRAMP ID

??? abstract "CDS-CSO-FID"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../definitions/#must){ data-preview } always include the FedRAMP ID of the related cloud service offering in all FedRAMP Certification Data once assigned, including all reports, notifications, and other communication that results from FedRAMP rules.


    ---

    _**Notes:**_

    - _The FedRAMP ID is supplied by FedRAMP after a cloud service offering is registered to be listed on the FedRAMP Marketplace - providers will need to use a placeholder until the FedRAMP ID is assigned._
    - _Many providers have multiple cloud service offerings or use internal names that don't align to public materials; using the FedRAMP ID ensures we can easily align the communication with a specific cloud service offering._
    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Cloud Service Offering](../definitions/#cloud-service-offering){ data-preview }
### FedRAMP Certification Reports

??? abstract "CDS-CSO-FRC"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../definitions/#must){ data-preview } include FedRAMP Certification Reports with their FedRAMP Certification Data without inappropriate modifications, and make such reports available within 2 weeks of receiving the materials from FedRAMP.

    **Timeframe:** 2 weeks


    ---

    _**Note:** FedRAMP supplies Certification Reports for all cloud service offerings following the Program Certification path as part of the initial and ongoing FedRAMP Certification process, and may provide Certification Reports for cloud service offerings following the Agency Certification path._

    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Certification Path](../definitions/#certification-path){ data-preview }, [Cloud Service Offering](../definitions/#cloud-service-offering){ data-preview }
### Availability Reporting

??? abstract "CDS-CSO-AVR"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    === "Class A"
        Providers [SHOULD](../definitions/#should){ data-preview } maintain a web service, available to all necessary parties, that indicates current and historical availability of core services within the cloud service offering over at least the past 30 days, including availability incidents, in both human-readable and machine-readable formats; this service [SHOULD](../definitions/#should){ data-preview } be available even if the primary cloud service offering is unavailable.

        ---

        _**Note:** This service may be separate from the trust center._

    === "Class B"
        Providers [MUST](../definitions/#must){ data-preview } maintain a web service, available to all necessary parties, that indicates current and historical availability of core services within the cloud service offering over at least the past 30 days, including availability incidents, in both human-readable and machine-readable formats; this service [MUST](../definitions/#must){ data-preview } be available even if the primary cloud service offering is unavailable.

        ---

        _**Note:** This service may be separate from the trust center._

    === "Class C"
        Providers [MUST](../definitions/#must){ data-preview } maintain a web service, available to all necessary parties, that indicates current and historical availability of core services within the cloud service offering over at least the past 30 days, including availability incidents, in both human-readable and machine-readable formats; this service [MUST](../definitions/#must){ data-preview } be available even if the primary cloud service offering is unavailable.

        ---

        _**Note:** This service may be separate from the trust center._

    === "Class D"
        Providers [MUST](../definitions/#must){ data-preview } maintain a web service, available to all necessary parties, that indicates current and historical availability of core services within the cloud service offering over at least the past 30 days, including availability incidents, in both human-readable and machine-readable formats; this service [MUST](../definitions/#must){ data-preview } be available even if the primary cloud service offering is unavailable.

        ---

        _**Note:** This service may be separate from the trust center._


    ---
    **Terms:** [All Necessary Parties](../definitions/#all-necessary-parties){ data-preview }, [Cloud Service Offering](../definitions/#cloud-service-offering){ data-preview }, [Incident](../definitions/#incident){ data-preview }, [Machine-Readable](../definitions/#machine-readable){ data-preview }
### Use Trust Centers

??? abstract "CDS-CSO-UTC"
    **Changelog:**
    { data-search-exclude }


    - **2026-12-01:** Changed the Class A force to MAY. (more details in [this GitHub issue](https://github.com/FedRAMP/rules/issues/59))
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    === "Class A"
        **Related JSON Schema:** [FedRAMP Certification Package Overview (FRC-CSO-PKG)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json)

        Providers [MAY](../definitions/#may){ data-preview } use a FedRAMP-compatible trust center to store and share FedRAMP Certification Data with all necessary parties.

        ---

        _**Note:** If a provider already uses a basic trust center service that isn't FedRAMP-compatible, it may continue to do so but should be aware of the limitations and plan to transition to a more advanced trust center that will support federal assurance requirements in the long run. Some sort of trust center is still necessary, please don't expect to just email security materials back and forth!_

    === "Class B"
        **Related JSON Schema:** [FedRAMP Certification Package Overview (FRC-CSO-PKG)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json)

        Providers [MUST](../definitions/#must){ data-preview } use a FedRAMP-compatible trust center to store and share FedRAMP Certification Data with all necessary parties.

        ---

        _**Note:** Rules for FedRAMP-Compatible Trust Centers are explained in the Certification Data Sharing Rules under the FedRAMP-Compatible Trust Centers section (id: CDS-TRC)._

    === "Class C"
        **Related JSON Schema:** [FedRAMP Certification Package Overview (FRC-CSO-PKG)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json)

        Providers [MUST](../definitions/#must){ data-preview } use a FedRAMP-compatible trust center to store and share FedRAMP Certification Data with all necessary parties.

        ---

        _**Note:** Rules for FedRAMP-Compatible Trust Centers are explained in the Certification Data Sharing Rules under the FedRAMP-Compatible Trust Centers section (id: CDS-TRC)._

    === "Class D"
        **Related JSON Schema:** [FedRAMP Certification Package Overview (FRC-CSO-PKG)](https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json)

        Providers [MUST](../definitions/#must){ data-preview } use a FedRAMP-compatible trust center to store and share FedRAMP Certification Data with all necessary parties.

        ---

        _**Note:** Rules for FedRAMP-Compatible Trust Centers are explained in the Certification Data Sharing Rules under the FedRAMP-Compatible Trust Centers section (id: CDS-TRC)._


    ---
    **Terms:** [All Necessary Parties](../definitions/#all-necessary-parties){ data-preview }, [Certification Data](../definitions/#certification-data){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
### Consistency Between Formats

??? abstract "CDS-CSO-CBF"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../definitions/#must){ data-preview } use automation to ensure information remains consistent between human-readable and machine-readable formats when FedRAMP Certification Data is provided in both formats.


    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Machine-Readable](../definitions/#machine-readable){ data-preview }
### Responsible Information Sharing

??? abstract "CDS-CSO-RIS"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../definitions/#must){ data-preview } provide sufficient information in FedRAMP Certification Data to support agency authorization decisions but [SHOULD NOT](../definitions/#should-not){ data-preview } include sensitive information that would likely enable a threat actor to gain unauthorized access, cause harm, disrupt operations, or otherwise have a negative adverse impact on the cloud service offering.


    ---

    _**Note:** This is not a license to exclude accurate risk information, but specifics that would likely lead to compromise should be abstracted. A breach of confidentiality with FedRAMP Certification Data should be anticipated by a secure cloud service provider._


    ??? tip "Tips on sensitive information in FedRAMP Certification Data"

        **Key Tests:**

        - Passwords, API keys, access credentials, etc.


        - Excessive detail about methodology that exposes weaknesses


        - Personally identifiable information about employees


        **Examples:**

        - DON'T: "In an emergency, an administrator with physical access to a system can log in using "secretadmin" with the password "pleasewutno""


        - DO: "In an emergency, administrators with physical access can log in directly."


        - DON'T: "All backup MFA credentials are stored in a SuperSafe Series 9000 safe in the CEOs office."


        - DO: "All backup MFA credentials are stored in a UL Class 350 safe in a secure location with limited access."


        - DON'T: "During an incident, the incident response team lead by Jim Smith (555-0505) will open a channel at the conference line (555-0101 #97808 passcode 99731)..."


        - DO: "During an incident, the incident response team will coordinate over secure channels."


    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Cloud Service Offering](../definitions/#cloud-service-offering){ data-preview }, [Likely](../definitions/#likely){ data-preview }
### Include Relevant Policies

??? abstract "CDS-CSO-IRP"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MUST](../definitions/#must){ data-preview } supply all relevant policies and procedures in the FedRAMP Certification Data, including a human-readable and machine-readable reference that explains at least the following about each included policy and procedure:

    1. Name of policy or procedure
    1. Name of file, document, web page, etc.
    1. Brief summary of policy or procedure
    1. Word count of document
    1. Current version
    1. Date of last update
    1. Related FedRAMP Practices (if applicable)



    **Artifacts:**

    - Explanation of how to access this information.

    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [FedRAMP Practices](../definitions/#fedramp-practices){ data-preview }, [Machine-Readable](../definitions/#machine-readable){ data-preview }
### Historical FedRAMP Certification Data

??? abstract "CDS-CSO-HAD"
    **Changelog:**
    { data-search-exclude }


    - **2026-12-01:** Changed Class A to MAY, added note clarifying this rule. (more details in [this GitHub issue](https://github.com/FedRAMP/rules/issues/59))
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    === "Class A"
        Providers [MAY](../definitions/#may){ data-preview } supply snapshots of FedRAMP Certification Data aligned to Ongoing Certification Reports to all necessary parties; these snapshots [MAY](../definitions/#may){ data-preview } be available for the duration of FedRAMP Certification.

        ---

        _**Notes:**_

        - _This basically means just providing historical snapshots when available, but instead of every single change you can just show historical data from the last Ongoing Certification Report. It's useful for FedRAMP or customers to sometimes go back and look at what things looked like last year to compare to now and understand trends over time._
        - _Historical snapshots do not need to be reconstructed for periods before the provider's first Ongoing Certification Report, but should be maintained for all subsequent Ongoing Certification Reports._
        **Artifacts:**

        - Explanation of how to access this information.

    === "Class B"
        Providers [MUST](../definitions/#must){ data-preview } supply snapshots of FedRAMP Certification Data aligned to Ongoing Certification Reports to all necessary parties; these snapshots [MUST](../definitions/#must){ data-preview } be available for the duration of FedRAMP Certification.

        ---

        _**Notes:**_

        - _This basically means just providing historical snapshots when available, but instead of every single change you can just show historical data from the last Ongoing Certification Report. It's useful for FedRAMP or customers to sometimes go back and look at what things looked like last year to compare to now and understand trends over time._
        - _Historical snapshots do not need to be reconstructed for periods before the provider's first Ongoing Certification Report, but should be maintained for all subsequent Ongoing Certification Reports._
        **Artifacts:**

        - Explanation of how to access this information.

    === "Class C"
        Providers [MUST](../definitions/#must){ data-preview } supply snapshots of FedRAMP Certification Data aligned to Ongoing Certification Reports to all necessary parties; these snapshots [MUST](../definitions/#must){ data-preview } be available for the duration of FedRAMP Certification.

        ---

        _**Notes:**_

        - _This basically means just providing historical snapshots when available, but instead of every single change you can just show historical data from the last Ongoing Certification Report. It's useful for FedRAMP or customers to sometimes go back and look at what things looked like last year to compare to now and understand trends over time._
        - _Historical snapshots do not need to be reconstructed for periods before the provider's first Ongoing Certification Report, but should be maintained for all subsequent Ongoing Certification Reports._
        **Artifacts:**

        - Explanation of how to access this information.

    === "Class D"
        Providers [MUST](../definitions/#must){ data-preview } supply snapshots of FedRAMP Certification Data aligned to Ongoing Certification Reports to all necessary parties; these snapshots [MUST](../definitions/#must){ data-preview } be available for the duration of FedRAMP Certification.

        ---

        _**Notes:**_

        - _This basically means just providing historical snapshots when available, but instead of every single change you can just show historical data from the last Ongoing Certification Report. It's useful for FedRAMP or customers to sometimes go back and look at what things looked like last year to compare to now and understand trends over time._
        - _Historical snapshots do not need to be reconstructed for periods before the provider's first Ongoing Certification Report, but should be maintained for all subsequent Ongoing Certification Reports._
        **Artifacts:**

        - Explanation of how to access this information.


    ---
    **Terms:** [All Necessary Parties](../definitions/#all-necessary-parties){ data-preview }, [Certification Data](../definitions/#certification-data){ data-preview }, [FedRAMP Certification Report](../definitions/#fedramp-certification-report){ data-preview }, [Ongoing Certification](../definitions/#ongoing-certification){ data-preview }, [Ongoing Certification Report (OCR)](../definitions/#ongoing-certification-report-ocr){ data-preview }
### Per-Service Certification Materials

??? abstract "CDS-CSO-PSM"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    === "Class B"
        Providers [MAY](../definitions/#may){ data-preview } supply per-service FedRAMP Certification materials.

        ---

        _**Notes:**_

        - _Providers determine what they consider to be separate services, based on maximizing the customer experience for agencies who may only adopt some services and not others._
        - _Providers are encouraged to provide a single comprehensive set of materials for all shared aspects of the service offering and only provide separate materials for unique aspects of each service to minimize the burden on providers and agencies._
        **Artifacts:**

        - Explanation of the supplied materials, including how to access and use them.

    === "Class C"
        Providers [MAY](../definitions/#may){ data-preview } supply per-service FedRAMP Certification materials.

        ---

        _**Notes:**_

        - _Providers determine what they consider to be separate services, based on maximizing the customer experience for agencies who may only adopt some services and not others._
        - _Providers are encouraged to provide a single comprehensive set of materials for all shared aspects of the service offering and only provide separate materials for unique aspects of each service to minimize the burden on providers and agencies._
        **Artifacts:**

        - Explanation of the supplied materials, including how to access and use them.

    === "Class D"
        Providers [MUST](../definitions/#must){ data-preview } supply per-service FedRAMP Certification materials.

        ---

        _**Notes:**_

        - _Providers determine what they consider to be separate services, based on maximizing the customer experience for agencies who may only adopt some services and not others._
        - _Providers are encouraged to provide a single comprehensive set of materials for all shared aspects of the service offering and only provide separate materials for unique aspects of each service to minimize the burden on providers and agencies._
        **Artifacts:**

        - Explanation of the supplied materials, including how to access and use them.


    **This rule does not apply for Class A.**

### Responsible Public Package Sharing

??? abstract "CDS-CSO-RPS"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [MAY](../definitions/#may){ data-preview } responsibly share some or all of the information in a FedRAMP Certification Package publicly or with other parties if the provider determines doing so will NOT likely have an adverse effect on the cloud service offering.



    **Artifacts:**

    - Explanation of if and how this information is shared with other parties.

    ---
    **Terms:** [Certification Package](../definitions/#certification-package){ data-preview }, [Cloud Service Offering](../definitions/#cloud-service-offering){ data-preview }, [Likely](../definitions/#likely){ data-preview }, [Responsibly](../definitions/#responsibly){ data-preview }
## FedRAMP-Compatible Trust Centers {#fedramp-compatible-trust-centers}

These rules apply to trust centers that are FedRAMP-compatible.

<div class="subset-applicability" role="group" aria-label="Applicability">
<span class="subset-applicability__group subset-applicability__group--types"><span class="subset-applicability__label">Type:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">20x</span><span class="subset-applicability__tag">Rev5</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--paths"><span class="subset-applicability__label">Path:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Program</span><span class="subset-applicability__tag">Agency</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Class:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span><span class="subset-applicability__tag">Class C</span><span class="subset-applicability__tag">Class D</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--affects"><span class="subset-applicability__label">Audience:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Providers</span></span></span>
</div>

### Uninterrupted Sharing

??? abstract "CDS-TRC-USH"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Trust centers [MUST](../definitions/#must){ data-preview } share FedRAMP Certification Data with all necessary parties without interruption.


    ---

    _**Note:** "Without interruption" means that parties should not have to request manual approval each time they need to access FedRAMP Certification Data or go through a complicated process. The preferred way of ensuring access without interruption is to use on-demand just-in-time access provisioning._

    ---
    **Terms:** [All Necessary Parties](../definitions/#all-necessary-parties){ data-preview }, [Certification Data](../definitions/#certification-data){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
### Programmatic Access

??? abstract "CDS-TRC-PAC"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Trust centers [MUST](../definitions/#must){ data-preview } provide documented programmatic access to all FedRAMP Certification Data, including programmatic access to human-readable materials.



    **Artifacts:**

    - URL to the documentation for programmatic access.

    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
### Agency Access Inventory

??? abstract "CDS-TRC-AAI"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Trust centers [MUST](../definitions/#must){ data-preview } maintain an inventory and history of federal agency users or systems with access to FedRAMP Certification Data and [MUST](../definitions/#must){ data-preview } make this information available to FedRAMP upon request.



    **Artifacts:**

    - Explanation of how FedRAMP can obtain this information.

    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
### Access Logging

??? abstract "CDS-TRC-ACL"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Trust centers [MUST](../definitions/#must){ data-preview } log access to FedRAMP Certification Data and store summaries of access for at least six months; such information, as it pertains to specific parties, [SHOULD](../definitions/#should){ data-preview } be made available upon request by those parties.



    **Artifacts:**

    - Explanation of how the appropriate parties can obtain this log information.

    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
### No Required Agreements for FedRAMP

??? abstract "CDS-TRC-NDA"
    **Changelog:**
    { data-search-exclude }


    - **2026-12-01:** Added in response to consistent problems limiting FedRAMP's ability to review applications. (more details in [this GitHub issue](https://github.com/FedRAMP/rules/issues/56))
    { data-search-exclude }




!!! quote ""
    Trust centers [MUST NOT](../definitions/#must-not){ data-preview } require FedRAMP to accept an agreement on behalf of the General Services Administration to access FedRAMP Certification Data; this includes non-disclosure agreements, terms of service, license agreements, or any other agreement.


    ---

    _**Notes:**_

    - _Personnel representing the federal government (including federal employees and contractors) are not allowed sign agreements on behalf of the government unless the agreement has been reviewed and approved by counsel._
    - _NDAs or similar are not necessary when providing information to the government to protect a company's sensitive information because the Trade Secrets Act of 1948 (18 U.S. Code § 1905) already prohibits the government from unauthorized disclosure of such information and provides criminal penalties for doing so._
    - _These notes are not legal advice and should not be considered as such, they are simply information provided for awareness; please consider an attorney as appropriate before making any decisions._
    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
### Human and Machine-Readable Certification Data

??? abstract "CDS-TRC-HMR"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Trust centers [SHOULD](../definitions/#should){ data-preview } make FedRAMP Certification Data available to view and download in both human-readable and machine-readable formats.


    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Machine-Readable](../definitions/#machine-readable){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
### Self-Service Access Management

??? abstract "CDS-TRC-SSM"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Trust centers [SHOULD](../definitions/#should){ data-preview } include features that encourage all necessary parties to provision and manage access to FedRAMP Certification Data for their users and services directly.



    **Artifacts:**

    - URL or explanation how to access documentation of these features and capabilities.

    ---
    **Terms:** [All Necessary Parties](../definitions/#all-necessary-parties){ data-preview }, [Certification Data](../definitions/#certification-data){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
### No Required Agreements for Agencies

??? abstract "CDS-TRC-NAA"
    **Changelog:**
    { data-search-exclude }


    - **2026-12-01:** Added in response to consistent problems limiting agency's ability to review applications. (more details in [this GitHub issue](https://github.com/FedRAMP/rules/issues/56))
    { data-search-exclude }




!!! quote ""
    Trust centers [SHOULD NOT](../definitions/#should-not){ data-preview } require federal agency representatives to accept an agreement on behalf of their agency to access FedRAMP Certification Data; this includes non-disclosure agreements, terms of service, license agreements, or any other agreement.


    ---

    _**Notes:**_

    - _This is not a full MUST NOT for agencies because there may be circumstances where an agreement is legally required or appropriate._
    - _Personnel representing the federal government (including federal employees and contractors) are not allowed sign agreements on behalf of the government unless the agreement has been reviewed and approved by counsel._
    - _NDAs or similar are not necessary when providing information to the government to protect a company's sensitive information because the Trade Secrets Act of 1948 (18 U.S. Code § 1905) already prohibits the government from unauthorized disclosure of such information and provides criminal penalties for doing so._
    - _These notes are not legal advice and should not be considered as such, they are simply information provided for awareness; please consider an attorney as appropriate before making any decisions._
    ---
    **Terms:** [Certification Data](../definitions/#certification-data){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
## Using a Trust Center {#using-a-trust-center}

These rules apply to providers that are using a FedRAMP-compatible trust center instead of USDA Connect; they DO NOT apply to providers using USDA Connect.

<div class="subset-applicability" role="group" aria-label="Applicability">
<span class="subset-applicability__group subset-applicability__group--types"><span class="subset-applicability__label">Type:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">20x</span><span class="subset-applicability__tag">Rev5</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--paths"><span class="subset-applicability__label">Path:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Program</span><span class="subset-applicability__tag">Agency</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Class:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class A</span><span class="subset-applicability__tag">Class B</span><span class="subset-applicability__tag">Class C</span><span class="subset-applicability__tag">Class D</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--affects"><span class="subset-applicability__label">Audience:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Providers</span></span></span>
</div>

### Agency Access

??? abstract "CDS-UTC-AGA"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }




!!! quote ""
    Providers [SHOULD](../definitions/#should){ data-preview } supply access to the FedRAMP Certification Package with agencies upon request.



    **Artifacts:**

    - URL or explanation of how to request these materials.
    - Explanation of how the provider decides whether or not to share these materials or other related policies.

    ---
    **Terms:** [Certification Package](../definitions/#certification-package){ data-preview }
## Rev5-Specific Provider Responsibilities {#rev5-specific-provider-responsibilities}

These rules apply to providers for FedRAMP Rev5 Certifications.

<div class="subset-applicability" role="group" aria-label="Applicability">
<span class="subset-applicability__group subset-applicability__group--types"><span class="subset-applicability__label">Type:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Rev5</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--paths"><span class="subset-applicability__label">Path:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Program</span><span class="subset-applicability__tag">Agency</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--classes"><span class="subset-applicability__label">Class:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Class B</span><span class="subset-applicability__tag">Class C</span><span class="subset-applicability__tag">Class D</span></span></span><br>
<span class="subset-applicability__group subset-applicability__group--affects"><span class="subset-applicability__label">Audience:</span> <span class="subset-applicability__values"><span class="subset-applicability__tag">Providers</span></span></span>
</div>

### Trust Center Migration

??? abstract "CDS-CSF-TCM"
    **Changelog:**
    { data-search-exclude }


    - **2026-06-24:** Official launch of the FedRAMP Consolidated Rules for 2026.
    { data-search-exclude }


!!! warning "This FRR includes a notification requirement!"
    - Notify FedRAMP via email: [info@fedramp.gov](mailto:info@fedramp.gov).
    - Notify Agency Customers via the appropriate recipient-specific method: Agency Security Contact (varies by agency).


!!! quote ""
    Providers [MUST](../definitions/#must){ data-preview } notify all necessary parties when migrating to a trust center and [MUST](../definitions/#must){ data-preview } provide information in their existing USDA Connect Community Portal secure folders explaining how to use the trust center to obtain FedRAMP Certification Data.


    ---
    **Terms:** [All Necessary Parties](../definitions/#all-necessary-parties){ data-preview }, [Certification Data](../definitions/#certification-data){ data-preview }, [Trust Center](../definitions/#trust-center){ data-preview }
