# Hamza Berrahou El Badmoussi

I work on network security, Internet measurement, and signal processing, and I
like the part of the job that comes after the demo: reproducible runs, tests that
mean something, and documentation that states where a model stops being true.

Most of what is here answers one concrete question with a small, complete system
rather than a framework.

## Selected work

### [internet-observatory](https://github.com/poppy53l/internet-observatory)

A reproducible measurement of the email authentication records published by 78
named Spanish domains.

SPF, DMARC, DKIM, and MX for a fixed population — 46 universities, 8 public
administrations, and 24 critical services — resolved over DNS-over-HTTPS and
committed as dated snapshots with the method and domain list beside them. The
tool is the means; the snapshot is the product, and later runs can be compared
with it instead of starting over.

The first snapshot found 27 of 78 domains (35%; 95% CI 25–46%) publishing DMARC
at `p=reject`. The aggregate hides the useful split: 71% of critical services,
20% of universities, and 12% of public administrations. A second snapshot two
days later reproduced every scored field, and a one-page campus IT brief turns
one result into a recommendation. The report is explicit that this is a
convenience sample, not a national estimate.

`Python` · `DNS` · `measurement` · `reproducibility`

### [security-triage-agent](https://github.com/poppy53l/security-triage-agent)

Rule-based incident triage where every finding cites its evidence, and the
evaluation reports the misses as well as the wins.

A local, read-only agent that reads authentication and cloud activity logs,
correlates related findings into incidents, and proposes response actions. Each
finding cites event ids and maps to ATT&CK; critical actions require explicit
approval; the executor is simulated; and every decision lands in a hash-chained
audit log that verifies offline. `investigate` pivots from one actor, address,
rule, or event to everything connected to it.

On a separate 28-event holdout that was not used for tuning, the unchanged rules
scored 4 true positives, 1 false alarm on a legitimate bulk export, and 1 miss
on a low-volume spray: 80% precision, 80% recall. Two unrelated incidents for the
same account and address, four hours apart, stayed separate. The README shows the
expected-versus-actual table rather than a clean number.

175 tests, 97% branch coverage, CI on Python 3.11–3.12.

`Python` · `detection engineering` · `incident response` · `audit`

### [acl-policy-checker](https://github.com/poppy53l/acl-policy-checker)

Finds the ACL line where the intended network policy and the router's simulated
behaviour disagree — including the reply path.

A policy-as-code checker that models a routed network, walks every host pair and
service through the ingress and egress ACLs, and checks the return direction for
TCP and ICMP. It separates a security hole (`VIOLATION`) from a broken service
(`OUTAGE`) and names the exact line that decided each result. Seven reference
configurations reproduce the review failures that syntax checks miss: a broad
permit shadowing a deny, an ACL never bound to an interface, a missing reply
rule.

100 checks per configuration, 106 tests, 94% branch coverage, CI on Python
3.10–3.12, no runtime dependencies.

`Python` · `network security` · `Cisco` · `policy-as-code`

### [detector-pulse-filter-sim](https://github.com/poppy53l/detector-pulse-filter-sim)

Measures how much a simple filter improves a synthetic detector pulse, and what
that improvement costs in peak height and timing.

Fifty noise realisations per level, a moving-average family, a causal exponential
smoother, and a matched-filter baseline, all generated from code committed beside
the results. Under a 1% peak-bias and 5-sample timing constraint, the best window
shifts from 13 to 19 to 21 samples as noise rises. The matched filter removes
nearly all peak bias at low noise (−3.32% → −0.01%) and cuts timing jitter by
about 4× at medium noise, but it needs a reliable template; wide windows smooth
more and under-read the peak by roughly 20%.

All signals are synthetic, and the repository says so on the first screen. 33
tests and committed metrics.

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
