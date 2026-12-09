# Hamza Berrahou El Badmoussi

I work on network security, Internet measurement, and signal processing, and I
like the part of the job that comes after the demo: reproducible runs, tests that
mean something, and documentation that states where a model stops being true.

Most of what is here answers one concrete question with a small, complete system
rather than a framework.

## Selected work

### [internet-observatory](https://github.com/poppy53l/internet-observatory)

Reproducible measurement of published email authentication settings across 78
Spanish domains.

A fixed, named population of 78 domains, resolved over DNS-over-HTTPS, with SPF,
DMARC, DKIM, and MX collected into committed snapshots. The tool is the means;
the snapshot is the product. Each run stores its method and a validated
population grouping, so the next snapshot can be compared with the previous one
instead of being a one-off.

27 of 78 domains (35%; 95% CI 25-46%) publish DMARC at `p=reject`. The aggregate
hides a split: critical services are at 71%, universities at 20%, and public
administrations at 12%. Every share carries a Wilson interval, and the report
states that the list is a convenience sample, not a national estimate.

`Python` · `DNS` · `measurement` · `Internet governance`

### [security-triage-agent](https://github.com/poppy53l/security-triage-agent)

Rule-based log triage that cites evidence and documents what it got right and
wrong on a separate test dataset.

A local, read-only triage agent that reads authentication and cloud activity
logs, correlates related findings into incidents, and proposes response actions.
Every finding cites event ids and maps to ATT&CK techniques; critical actions
require explicit approval; the executor is simulated; and every decision is
written to a hash-chained audit log that verifies offline.

On a separate 28-event holdout that was not used for tuning, the unchanged rules
got 4 findings right, produced 1 false alarm on a legitimate bulk export, and
missed 1 low-volume spray pattern (80% precision, 80% recall). Two unrelated
incidents involving the same account and address stayed separate. The README
shows the expected-versus-actual table instead of hiding the failure.

175 tests, 97% branch coverage, CI on Python 3.11–3.12.

`Python` · `incident response` · `detection engineering` · `audit`

### [acl-policy-checker](https://github.com/poppy53l/acl-policy-checker)

Compares intended network policy with simulated router behavior and identifies
the ACL rule behind a mismatch.

A policy-as-code checker that models a routed network, evaluates every host pair
and service through the ingress and egress ACL path, then checks the reply
direction for TCP and ICMP, and classifies each result as a hole (`VIOLATION`)
or a broken service (`OUTAGE`). Every finding names the exact ACL line that
decided it.

100 conversations per configuration, 106 tests, 94% branch coverage, CI on Python
3.10–3.12, installable CLI, text and JSON output.

`Python` · `network security` · `Cisco` · `policy-as-code`

### [detector-pulse-filter-sim](https://github.com/poppy53l/detector-pulse-filter-sim)

Compares how filters reduce noise while affecting peak height and timing in
synthetic detector pulses.

A reproducible simulation of filter families recovering a detector-like pulse
from additive noise, scoring each one on peak height and timing accuracy. A
matched-filter baseline shows where the simple smoothers stop being optimal. All
signals are synthetic and the repository says so on the first screen.

33 tests, committed metrics, and figures generated from the same code.

`Python` · `NumPy` · `signal processing` · `simulation`

## Working on

The observatory is the long-running thread: new snapshots at a fixed cadence,
then DNSSEC and RPKI modules on the same data model, so that posture can be
tracked over time rather than described once.

## How I work

- **Reproducible over impressive.** Deterministic output, collection times stored
  with the data, inputs committed next to results.
- **Test the claim, not the function.** Scenario suites that would fail if the
  documented result changed.
- **Say where the model stops.** Each repository has a limitations section, and
  it is meant to be read.

## Toolbox

`Python` · `pytest` · `GitHub Actions` · `Linux` · `Git` · `DNS` · `Scapy` ·
`NumPy` · `Matplotlib` · `Cisco-style ACLs`

## Contact

The best way to reach me is an issue on any of the repositories above.
