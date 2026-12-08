---
title: Meitrack ASPC102 valid and invalid counts
description: "The ASPC102 counts a passenger only after all 3 detection lines are crossed in order while the door is open. IN and OUT are valid, IP and OP aren't."
tags:
  - legacy
---

# Meitrack ASPC102 valid and invalid counts

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

How does the Meitrack ASPC102 decide whether a passenger count is valid?

## Answer

The ASPC102 counts a passenger as valid only when the passenger crosses all 3 detection lines in order while the door is open. The door is open while its input on the T633L is active: input 2 for one door, input 4 for the other.

The ASPC102 web page opens at the IP address of the ASPC102. It shows 3 lines across the doorway: line 1 at the outer edge, line 2 in the middle, and line 3 at the inner edge. It also shows 4 counters:

* **IN**: a valid entry. The passenger crossed line 1, line 2, and line 3, and entered the bus.
* **OUT**: a valid exit. The passenger crossed the 3 lines in the opposite order and left the bus.
* **IP**: an invalid entry. The passenger crossed line 1 and line 2, then turned back across line 1 without reaching line 3.
* **OP**: an invalid exit. The passenger turned back in the same way on the way out.

The T633L sends only the IN and OUT counts to Navixy. IP and OP stay on the ASPC102. To count only real passages, keep the detection box, the yellow frame on the web page, small, so that the 3 lines cover only the doorway. A box that reaches into the bus also counts passengers who only stand inside.

## Links

* [Meitrack T633L sends zero passenger counts](meitrack-t633l-sends-zero-passenger-counts.md)
