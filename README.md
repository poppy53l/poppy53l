# Hamza Berrahou El Badmoussi

I work on network security, Internet measurement, and signal processing, and I
like the part of the job that comes after the demo: reproducible runs, tests that
mean something, and documentation that states where a model stops being true.

Most of what is here answers one concrete question with a small, complete system
rather than a framework.

## Selected work

### [internet-observatory](https://github.com/poppy53l/internet-observatory)

How do 78 Spanish domains configure email authentication?

A reproducible measurement of SPF, DMARC, DKIM, and MX for a fixed, named
population of 78 domains, resolved over DNS-over-HTTPS. The tool is the means;
the snapshot is the product. Each run is committed with its method and a
validated population grouping, so the next snapshot can be compared with the
previous one instead of being a one-off.

27 of 78 domains (35%; 95% CI 25-46%) publish DMARC at `p=reject`. The aggregate
hides a split: critical services are at 71%, universities at 20%, and public
administrations at 12%. Every share carries a Wilson interval, and the report
states that the list is a convenience sample, not a national estimate.

`Python` · `DNS` · `measurement` · `Internet governance`

### [acl-policy-checker](https://github.com/poppy53l/acl-policy-checker)

Comparing what router ACLs do with what the security policy intended.

A policy-as-code checker that models a routed network, evaluates every host pair
and service through the ingress and egress ACL path, then checks the reply
direction for TCP and ICMP, and classifies each result as a hole (`VIOLATION`)
or a broken service (`OUTAGE`). Every finding names the exact ACL line that
decided it.

100 conversations per configuration, 106 tests, 94% branch coverage, CI on Python
3.10–3.12, installable CLI, text and JSON output.

`Python` · `network security` · `Cisco` · `policy-as-code`

### [dns-detector-audit](https://github.com/poppy53l/dns-detector-audit)

Do DNS detectors survive real traffic?

An audit of two shipped name heuristics — DGA entropy and tunneling shape — run
over 49,999 real query names. At the defaults, one name in 15 alerts. Calibrating
both to a 1% alert budget removes 90% of those alerts, but DGA recall falls from
74.9% to 13.3% and tunnel recall from 96.9% to 52.7% on a labelled stress set.
The analyzer is still there; the trade-off is the result.

`Python` · `DNS` · `measurement` · `alert calibration`

### [detector-pulse-filter-sim](https://github.com/poppy53l/detector-pulse-filter-sim)

How much can a simple filter improve a pulse measurement — and what does it cost?

A reproducible simulation of filter families recovering a detector-like pulse
from additive noise, scoring each one on peak height and timing accuracy. A
matched-filter baseline shows where the simple smoothers stop being optimal. All
signals are synthetic and the repository says so on the first screen.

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
