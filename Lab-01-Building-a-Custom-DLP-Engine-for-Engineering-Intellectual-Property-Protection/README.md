# Building a Reusable Custom DLP Dictionary and Engine in Zscaler Data Protection

[![Platform: Zscaler Data Protection](https://img.shields.io/badge/Platform-Zscaler%20Data%20Protection-0096D6?logo=zscaler&logoColor=white)](https://www.zscaler.com/products/data-protection)
[![Technology: DLP Dictionaries & Engines](https://img.shields.io/badge/Technology-DLP%20Dictionaries%20%26%20Engines-1F6FEB)](#detection-strategy)
[![Focus: Engineering IP Protection](https://img.shields.io/badge/Focus-Engineering%20Intellectual%20Property-6F42C1)](#business-scenario)
[![Status: Completed](https://img.shields.io/badge/Implementation-Completed-2DA44E)](#validation)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)

---

> [!IMPORTANT]
> This repository demonstrates a fictional enterprise implementation created for learning purposes. All company names, engineering projects, document identifiers, keywords, and sample data are fictional and should not be replaced with real customer or production data when testing Data Loss Prevention (DLP) controls.

---

# Overview

This repository demonstrates the complete process of designing, building, validating, and activating a reusable **Data Loss Prevention (DLP)** classification capability within **Zscaler Data Protection**.

Rather than relying solely on predefined compliance templates such as PCI, HIPAA, or Personally Identifiable Information (PII), this implementation models a realistic enterprise use case by protecting proprietary engineering intellectual property (IP).

The solution combines:

- A custom **Patterns & Phrases** dictionary
- Regular expression (Regex) identifiers
- Business-specific engineering terminology
- A reusable DLP Engine
- Threshold-based detection logic

Together, these components create reusable detection logic that can later be referenced by DLP policies across supported enforcement channels.

Although this repository demonstrates a single implementation scenario, it showcases the fundamental building blocks used when designing enterprise-grade DLP classification within Zscaler Data Protection.

---

# Repository Information

| Property | Value |
|-----------|-------|
| Platform | Zscaler Data Protection |
| Repository Type | Hands-on Engineering Case Study |
| Implementation | Custom DLP Dictionary & Engine |
| Difficulty | Intermediate |
| Estimated Completion Time | 20–30 Minutes |
| Enforcement Channel Demonstrated | Inline Web |
| Primary Objective | Build reusable DLP classification components |

---

# Table of Contents

- [Overview](#overview)
- [Business Scenario](#business-scenario)
- [Learning Objectives](#learning-objectives)
- [Skills Demonstrated](#skills-demonstrated)
- [Prerequisites](#prerequisites)
- [Architecture](#architecture)
- [Detection Strategy](#detection-strategy)
- [Why Use a Reusable DLP Engine?](#why-use-a-reusable-dlp-engine)
- [Implementation Procedure](#implementation-procedure)
- [Validation](#validation)
- [Key Takeaways](#key-takeaways)
- [References](#references)
- [Conclusion](#conclusion)

---

# Business Scenario

**Apex Manufacturing Ltd.** develops industrial automation systems and proprietary manufacturing technologies.

Its engineering teams routinely create documents containing confidential product information, including project identifiers, engineering drawing numbers, firmware build identifiers, prototype information, design specifications, and internal research documentation.

Unlike regulated information such as payment card numbers or national identifiers, engineering intellectual property is unique to the organization. Detecting this type of information requires custom business-specific classification rather than predefined compliance templates.

This implementation focuses on designing reusable DLP classification components instead of a specific enforcement policy.

By separating classification logic from enforcement, organizations can maintain a reusable DLP Engine that can later be referenced by multiple policies, simplifying administration while ensuring consistent detection across supported inspection channels.

---

# Learning Objectives

After completing this implementation, you will be able to:

- Create a custom **Patterns & Phrases** dictionary.
- Configure Regex-based detection for structured engineering identifiers.
- Add contextual business phrases for engineering intellectual property.
- Build a reusable DLP Engine using dictionary-based classification.
- Configure threshold-based detection expressions.
- Validate and activate reusable DLP components within Zscaler Data Protection.

---

# Skills Demonstrated

- Zscaler Data Protection
- DLP Dictionary Design
- Regex Pattern Development
- Business Data Classification
- Custom Data Detection
- Reusable DLP Engine Design
- Threshold-based Detection
- False Positive Reduction
- Engineering Intellectual Property Protection
- Configuration Activation Workflow

---

# Prerequisites

| Requirement | Details |
|------------|---------|
| Zscaler Tenant | Administrative access to the Zscaler Data Protection portal |
| Required Permissions | Ability to create Dictionaries, DLP Engines, and activate configuration |
| Test Content | Fictional engineering documentation only |
| Demonstrated Enforcement Channel | Inline Web |

---

# Architecture

```text
                          Engineering Document
                                   │
                                   ▼
         ┌────────────────────────────────────────────┐
         │ Custom DLP Dictionary                      │
         │                                            │
         │ • Regex Patterns                           │
         │ • Engineering Keywords                     │
         │ • Business Terminology                     │
         └────────────────────────────────────────────┘
                                   │
                                   ▼
         ┌────────────────────────────────────────────┐
         │ Engineering Intellectual Property Engine   │
         │                                            │
         │ Threshold > 2 Dictionary Matches           │
         └────────────────────────────────────────────┘
                                   │
                                   ▼
         ┌────────────────────────────────────────────┐
         │ Reusable Detection Logic                   │
         │                                            │
         │ Available for Organizational DLP Policies  │
         │ across supported enforcement channels      │
         └────────────────────────────────────────────┘
```

> [!NOTE]
> This repository focuses on the reusable detection components within **Zscaler Data Protection**. The custom dictionary and DLP Engine created in this implementation are designed to be referenced by DLP policies according to organizational requirements.

---

# Detection Strategy

The detection strategy implemented in this repository is designed to identify **engineering intellectual property (IP)** using a combination of structured identifiers and contextual business terminology.

Instead of relying on a single keyword or predefined compliance template, the solution combines multiple detection techniques to improve confidence while minimizing false positives.

The reusable DLP Engine references a custom dictionary containing both **Regex patterns** and **business phrases**, allowing engineering documents to be classified based on their overall content rather than a single match.

---

## Detection Workflow

```text
                Engineering Document
                         │
                         ▼
         Extract Structured Identifiers
                         │
                         ▼
          Match Regex Patterns & Keywords
                         │
                         ▼
            Count Dictionary Matches
                         │
                         ▼
       Dictionary Matches Greater Than 2?
               │                    │
             Yes                    No
               │                    │
               ▼                    ▼
      Engineering IP Match      No Match
```

This layered approach provides significantly higher confidence than relying on individual keywords alone.

---

# Why Use a Reusable DLP Engine?

A DLP Engine separates **classification logic** from **policy enforcement**.

Instead of recreating identical detection logic inside multiple DLP policies, organizations can create reusable engines that reference one or more dictionaries.

This architecture offers several operational benefits.

### Benefits

- Centralized detection logic
- Simplified policy maintenance
- Consistent classification across policies
- Reduced administrative overhead
- Improved scalability
- Easier policy tuning
- Reusable business-specific detection logic

In enterprise deployments, a single DLP Engine may be referenced by multiple policies while maintaining consistent detection behavior.

---

# Dictionary Configuration

The custom dictionary serves as the foundation of the detection logic.

Rather than detecting regulated information such as payment card numbers or government identifiers, this dictionary models proprietary engineering data unique to the organization.

## Dictionary Properties

| Setting | Value |
|----------|-------|
| Dictionary Name | `Apex Engineering Confidential` |
| Dictionary Type | `Patterns & Phrases` |
| Match Strategy | Match Any Pattern and Any Phrase |
| Purpose | Detect proprietary engineering documentation |

---

## Structured Identifier Patterns

The following Regular Expressions identify engineering identifiers commonly found in product development documentation.

| Indicator | Regular Expression | Example |
|-----------|--------------------|---------|
| Project Code | `PRJ-[0-9]{4}` | PRJ-4521 |
| Product Design ID | `PD-ENG-[0-9]{5}` | PD-ENG-84752 |
| Engineering Drawing | `DRW-[A-Z]{2}-[0-9]{5}` | DRW-ME-45120 |
| Firmware Build | `BUILD-[0-9]{4}\.[0-9]{2}` | BUILD-2026.07 |

These Regex patterns detect structured identifiers that are difficult to identify using simple keyword matching.

---

## Engineering Business Phrases

The dictionary also includes contextual business terminology that frequently appears within engineering documentation.

```text
Project Phoenix
Project Titan
Design Specification
Prototype
Engineering Drawing
Bill of Materials
BOM
Restricted Engineering
Internal Release
R&D Use Only
Company Confidential
```

Business phrases complement Regex detection by providing additional context that improves classification accuracy.

---

# Engine Configuration

The custom dictionary is referenced by a reusable DLP Engine that performs threshold-based classification.

## Engine Properties

| Setting | Value |
|----------|-------|
| Engine Name | Engineering Intellectual Property Engine |
| Demonstrated Enforcement Channel | Inline Web |
| Detection Expression | `(Apex Engineering Confidential > 2)` |
| Purpose | Demonstrates reusable engineering IP classification |

---

## Detection Logic

A document is classified as **Engineering Intellectual Property** when multiple indicators are detected together.

The detection engine evaluates:

- Structured engineering identifiers
- Business-specific engineering terminology
- Total dictionary match count

Only when the configured threshold is exceeded will the document be classified.

This approach significantly reduces false positives compared to single keyword detection.

---

# Why Use a Threshold?

A single engineering keyword such as **Prototype**, **Engineering Drawing**, or **Design Specification** may legitimately appear in ordinary documentation.

Likewise, an isolated project identifier alone may not necessarily indicate confidential information.

By requiring **more than two dictionary matches**, the detection engine increases confidence that the inspected document genuinely contains proprietary engineering intellectual property while reducing unnecessary alerts.

Threshold-based tuning is a common best practice in enterprise DLP deployments because it balances detection accuracy with operational efficiency.

---

# Implementation Procedure

This section demonstrates the end-to-end implementation of a reusable custom DLP Dictionary and DLP Engine within **Zscaler Data Protection**.

---

## Step 1 – Open Dictionaries & Engines

Navigate to:

**Policy → Common Resources → Dictionaries & Engines**

This workspace manages reusable dictionaries and DLP Engines used throughout Zscaler Data Protection.

From here, administrators can:

- Create custom dictionaries
- Manage existing dictionaries
- Build reusable DLP Engines
- Configure engine expressions
- Review detection logic

![DLP Dictionaries & Engines](screenshots/01-dlp-dictionaries-and-engines-home.png)

---

## Step 2 – Create the Custom Dictionary

Select **Add Dictionary** and configure the following settings.

| Field | Value |
|---------|--------|
| Name | Apex Engineering Confidential |
| Dictionary Type | Patterns & Phrases |
| Match Type | Match Any Patterns and Any Phrases |

This dictionary serves as the reusable classification layer for engineering intellectual property detection.

Rather than embedding detection directly into policies, all business-specific detection logic is centralized within this reusable dictionary.

![Create Custom Dictionary](screenshots/02-create-custom-dlp-dictionary.png)

---

## Step 3 – Configure Structured Identifier Patterns

Add the Regular Expression patterns defined earlier in the **Detection Strategy** section.

These identifiers represent structured engineering metadata commonly found within confidential product-development documentation.

Examples include:

- Project identifiers
- Drawing numbers
- Product design IDs
- Firmware build numbers

Regex-based detection provides greater precision than keyword-only classification because it identifies predictable business formats.

![Configure Regex Patterns](screenshots/03-configure-regex-patterns.png)

> [!TIP]
> Enterprise DLP implementations commonly combine structured Regex patterns with contextual keywords to improve detection confidence while minimizing false positives.

---

## Step 4 – Add Engineering Business Keywords

Populate the dictionary with engineering-specific terminology.

These contextual phrases help distinguish genuine engineering documentation from files that contain only isolated identifiers.

Examples include:

- Engineering Drawing
- Bill of Materials
- Prototype
- Company Confidential
- Restricted Engineering
- Design Specification

Using both structured identifiers and contextual business phrases creates a more accurate classification model than relying on either technique independently.

![Add Business Keywords](screenshots/04-add-business-keywords.png)

---

## Step 5 – Create the Reusable DLP Engine

Return to **Policy → Common Resources → Dictionaries & Engines** and select **Add DLP Engine**.

Configure the engine using the settings below.

| Field | Value |
|---------|--------|
| Name | Engineering Intellectual Property Engine |
| Demonstrated Channel | Inline Web |
| Description | Detect proprietary engineering information using reusable dictionary-based classification. |

The DLP Engine serves as the reusable detection component that references the custom dictionary created earlier.

Rather than embedding detection logic inside individual policies, the engine centralizes business-specific classification and can be reused wherever organizational policy requires.

![Create DLP Engine](screenshots/05-create-dlp-engine.png)

---

## Step 6 – Configure the Detection Expression

Within **Engine Builder**, select the **Apex Engineering Confidential** dictionary and configure the following detection expression.

```text
(Apex Engineering Confidential > 2)
```

This expression instructs the DLP Engine to trigger only when the document contains **more than two** dictionary matches.

Using threshold-based logic significantly improves detection confidence while minimizing alerts generated from isolated keywords or identifiers.

![Configure Engine Expression](screenshots/06-configure-engine-expression.png)

---

### Detection Logic

The classification process follows this decision model.

```text
Engineering Document
        │
        ▼
Dictionary Inspection
        │
        ▼
Regex + Business Keyword Matching
        │
        ▼
Dictionary Match Count
        │
        ▼
Matches > 2 ?
     │         │
    Yes        No
     │         │
     ▼         ▼
Engineering   No
IP Match     Detection
```

The engine classifies a document only after multiple independent indicators have been detected.

This layered approach provides substantially higher confidence than relying on individual keywords.

---

## Why Threshold-Based Detection?

Engineering documentation frequently contains common technical terminology that may also appear in non-sensitive documents.

Examples include:

- Prototype
- Drawing
- Engineering
- Design

Likewise, a single project identifier does not necessarily indicate confidential information.

By requiring multiple dictionary matches before classification, the DLP Engine reduces false positives while maintaining strong detection capability for genuine engineering intellectual property.

This tuning strategy reflects a common enterprise DLP design practice.

---

## Step 7 – Validate the Dictionary and DLP Engine

After saving the configuration, verify that both reusable components have been successfully created.

Expected results include:

- The **Engineering Intellectual Property Engine** appears in the DLP Engine list.
- The **Apex Engineering Confidential** dictionary appears in the Dictionary list.
- The engine references the correct dictionary.
- No validation errors are displayed.

### DLP Engine Successfully Created

![DLP Engine Created](screenshots/07-dlp-engine-created-successfully.png)

### Dictionary Successfully Created

![Dictionary Created](screenshots/08-custom-dictionary-created-successfully.png)

---

## Step 8 – Review Pending Changes

Like most enterprise security platforms, Zscaler separates configuration changes from deployment.

Before publishing changes, administrators should review the pending activation list to ensure only the intended modifications will be deployed.

Review the pending configuration.

![Pending Activation](screenshots/09-review-pending-activation.png)

---

## Step 9 – Activate the Configuration

Select **Activate** to publish the new dictionary and DLP Engine.

After activation completes successfully, the reusable classification components become available for policy assignment.

![Configuration Activated](screenshots/10-configuration-activated-successfully.png)

> [!WARNING]
> Configuration activation publishes all pending changes within the tenant.
>
> In production environments, administrators should always review the pending configuration list, follow organizational change-control procedures, and ensure unrelated configuration changes are not included in the deployment.

---

# Validation

Use the following checklist to verify a successful implementation.

| Validation Item | Expected Result |
|-----------------|-----------------|
| Custom Dictionary Created | Apex Engineering Confidential appears in the Dictionary list |
| Dictionary Type | Patterns & Phrases |
| Regex Patterns Configured | Project IDs, Drawing IDs, Product IDs, Firmware Builds |
| Business Keywords Added | Engineering terminology successfully configured |
| DLP Engine Created | Engineering Intellectual Property Engine appears in the Engine list |
| Detection Expression | `(Apex Engineering Confidential > 2)` |
| Demonstrated Channel | Inline Web |
| Configuration Activated | Activation completed successfully without errors |

---

# Engineering Best Practices

The implementation demonstrates several practices commonly used in enterprise DLP deployments.

- Build custom dictionaries for proprietary business information instead of relying exclusively on predefined compliance templates.
- Combine structured identifiers with contextual keywords to improve classification accuracy.
- Separate dictionaries from DLP Engines to maximize reusability.
- Use threshold-based detection to minimize false positives.
- Validate reusable components before referencing them within production policies.
- Review pending configuration prior to activation.
- Test detection logic using representative business documents before production rollout.

---

# Key Takeaways

- Effective DLP extends beyond compliance by protecting organization-specific intellectual property.
- Custom dictionaries enable detection of proprietary information unique to the business.
- Reusable DLP Engines simplify policy management and improve consistency across deployments.
- Combining Regex patterns with contextual business terminology significantly improves detection confidence.
- Threshold-based detection is an effective method for reducing false positives.
- Configuration activation represents the final stage of the deployment lifecycle.

---

# References

- Zscaler Data Protection
- DLP Dictionaries & Engines
- Patterns & Phrases Dictionaries
- DLP Engine Builder
- Inline Web Inspection
- Regular Expression (Regex) Pattern Matching

---

# Conclusion

This engineering case study demonstrates the complete lifecycle of designing reusable detection logic within **Zscaler Data Protection**.

A custom **Patterns & Phrases** dictionary was created to identify proprietary engineering intellectual property through a combination of structured identifiers and contextual business terminology. The dictionary was then referenced by a reusable **Engineering Intellectual Property DLP Engine**, which applies threshold-based matching logic to improve detection confidence while reducing false positives.

The implementation concludes with validation and configuration activation, making the reusable DLP components available for organizational policy assignment.

Although this repository demonstrates a single implementation scenario, it highlights core concepts used in enterprise DLP engineering, including custom data classification, Regex-based detection, reusable DLP Engine architecture, threshold tuning, and configuration lifecycle management.

---

## Repository Summary

**Platform:** Zscaler Data Protection

**Implementation:** Custom DLP Dictionary + Reusable DLP Engine

**Detection Methodology:**

- Patterns & Phrases Dictionary
- Regular Expression Matching
- Business Context Keywords
- Threshold-Based Classification

**Concepts Demonstrated:**

- Custom Data Classification
- Engineering Intellectual Property Protection
- Dictionary Design
- DLP Engine Design
- Detection Logic
- Configuration Validation
- Activation Workflow

---

⭐ If you found this repository useful, consider starring it to support continued cybersecurity and Data Loss Prevention engineering projects.
