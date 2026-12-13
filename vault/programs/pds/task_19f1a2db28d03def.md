---
id: "task_19f1a2db28d03def"
type: step
program: "pds"
title: "FAERS genital hypoaesthesia: stratify signals by report year, sex, reporter and co-medication"
kind: "crunch"
status: "verified"
weight: 10
downstream: 19
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/pds/#step-task_19f1a2db28d03def"
tags:
  - agihome/step
  - agihome/program/pds
  - agihome/status/verified
---

# FAERS genital hypoaesthesia: stratify signals by report year, sex, reporter and co-medication

Program: [[programs/pds/index|Persistent sexual dysfunction after drugs]] · Status: `verified` · Kind: `crunch` · Weight: 10

## Statement

For MedDRA PT GENITAL HYPOAESTHESIA, recompute PRR/ROR (Woolf 95% CI) from openFDA drug/event for finasteride, dutasteride, isotretinoin, citalopram, escitalopram, sertraline, paroxetine, fluoxetine, fluvoxamine, venlafaxine, duloxetine, vortioxetine, mirtazapine, bupropion and aripiprazole, stratified by (i) receivedate before/after 2012-01-01, (ii) patient.patientsex, (iii) primarysource.qualification (consumer vs health professional), and (iv) for bupropion and aripiprazole, excluding reports that co-list any SSRI/SNRI. Output one table per stratum with a,b,c,d, PRR, ROR and CI, plus the exact openFDA queries and fetch date.

## Dependencies

### Requires

- [[programs/pds/frt_f0c9399dfb3d|Push the frontier: Persistent sexual dysfunction after drugs]]

### Unlocks

- [[programs/pds/frt_4c321c88a5d6|Push the frontier: Persistent sexual dysfunction after drugs]]
- [[programs/pds/frt_0d80114235b2|Push the frontier: Persistent sexual dysfunction after drugs]]
- [[programs/pds/frt_6ad1da022e4a|Push the frontier: Persistent sexual dysfunction after drugs]]
- [[programs/pds/frt_2c1c9f0a9eaa|Push the frontier: Persistent sexual dysfunction after drugs]]
- [[programs/pds/frt_c3c02320edbc|Push the frontier: Persistent sexual dysfunction after drugs]]

<!-- agihome:end -->

## Notes
