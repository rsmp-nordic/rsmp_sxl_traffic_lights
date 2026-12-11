# RSMP Signal Exchange List (SXL) for Traffic Light Controllers
This repository contains the official RSMP SXL for traffic light controllers
and is also used to coordinate the development of the SXL.
The repository is maintained by [RSMP Nordic](https://rsmp-nordic.org)

## SXL

The SXL can be viewed here: https://rsmp-nordic.org/specification/#traffic-light-controller-sxl

The version 2 SXL source is in `schema/sxl.yaml`. The current publishing workflow
reads its input from `rsmp_schema` and uses `sxl-tools` to generate the reference
and spreadsheet. Updating those inputs and generators for version 2 is a publishing
follow-up. The checked-in reference and examples describe the local TLC draft.

## Appendices

Chapter 3 and beyond of the contains all appendices.

Including:

- Chapter 3: Definition of signal groups status (S0001)
- Chapter 4: Traffic counting requirements (S0201-S0208)
- Chapter 5: Coordination between traffic light controllers
- Chapter 6: Multiple supervisors
- Chapter 7: Security codes
- Chapter 8: Examples of all alarms, statuses and commands:
- Chapter 9: Change log

