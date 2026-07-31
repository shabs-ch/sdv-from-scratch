# SDV From Scratch

One vehicle function, migrated from a traditional ECU implementation to a
software-defined one, in place. Git tags mark each stage:

  v0-legacy-ecu  ->  v1-service-oriented  ->  v2-vss-abstraction
  ->  v3-containerized  ->  v4-orchestrated  ->  v5-ota

Written by someone with 21 years of automotive experience learning the
SDV stack, not by an SDV expert. See docs/gaps.md for what is deliberately
out of scope.

Confidence markers used throughout:
  [verified]            ran it, understand why it works
  [worked, unclear why] ran it, cannot fully explain it
  [reading only]        not built, discussed only

Status: Day 1 — environment setup.
