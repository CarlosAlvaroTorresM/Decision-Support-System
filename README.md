Decision-Support System

Author: Carlos Alvaro Torres Mariano

A rule-based decision-support framework designed to transform historical observations into structured forecasts, confidence assessments, historical pattern validation, and governed recommendations.

Repository Contents
1. Whitepaper

Decision-Support System WHITEPAPER

Read this document first.

The whitepaper explains:

The decision problem being addressed
System architecture and design philosophy
Signal extraction methodology
Confidence assessment framework
Divergence analysis
Historical statistical pattern recognition
Recommendation governance
Validation principles

This document serves as the conceptual and architectural foundation of the project.

2. Historical Validation Workbook

HISTORICAL DECISION-SUPPORT SYSTEM VALIDATION DATASET

Use the spreadsheet to understand:

End-to-end data flow
Feature engineering methodology
Comparative scoring
Confidence calculations
Divergence measurements
Historical statistical pattern recognition
Recommendation generation
Historical validation results
3. Historical Data Sample

2020-2022 LA LIGA-TIER1-SPAIN-DATA-SNIPPET-2

Representative historical data used during framework development, testing, validation, and pattern discovery.

4. Python Proof-of-Concept

Forecast_System_Python_v2.ipynb

Demonstrates the feasibility of translating spreadsheet-based logic into a modular software architecture.

Serves as a proof of concept for:

Logic portability
Automation
Modular design
Future scalability
Dataset processing
Rule implementation
Recommended Reading Order
Whitepaper
Historical Validation Workbook
Historical Data Sample
Python Proof-of-Concept
Core Principle

The framework separates:

Signal Extraction

↓

Comparative Scoring

↓

Forecast Generation

↓

Confidence Assessment

↓

Historical Pattern Validation

↓

Recommendation Governance

↓

Decision Output

This separation allows the system to distinguish between:

What appears likely?

and

What is sufficiently supported by available evidence?

The resulting architecture prioritizes confidence validation, historical precedent, independent verification, and defensible decision-making rather than prediction generation alone.
