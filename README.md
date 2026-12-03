# Netoryx project website

Static English presentation and documentation-based feature comparison for
Netoryx, an early-stage network lab project by Samhan.

## Content

- Project vision, the implemented offline Rust validator and local Studio editor.
- Dated, qualified KVM/disk/network and authentication milestones.
- A sourced comparison with PNETLab and current EVE-NG editions.
- Remaining connected runtime, HTTPS service and fresh-Linux/ISO/OVA/QCOW2 delivery gates.

The Netoryx application is a separate repository. The development log links
to the integrated evidence, including [PR 50](https://github.com/samhan-io/netoryx/pull/50),
[PR 54](https://github.com/samhan-io/netoryx/pull/54), [PR 55](https://github.com/samhan-io/netoryx/pull/55)
and [PR 59](https://github.com/samhan-io/netoryx/pull/59), which require repository access. This website does not contain application code,
guest images, an installer or a running emulator.

## Local preview

This site has no build step or external runtime dependencies. From this folder:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/`. All fonts and assets are local or system-provided;
the site contains no analytics, sign-up form or third-party scripts.

## GitHub Pages

The publication source is the root of the `gh-pages` branch. The initial website
is reviewed in a pull request against `main`; publishing this branch does not
merge the application or its design proposals. `.nojekyll` keeps the supplied
static files unchanged by Jekyll.

Intended project URL: https://samhan-io.github.io/netoryx-website/

## Maintaining the comparison

Each third-party feature must point to official publisher documentation. The
verification date records a documentation review, not a hands-on benchmark.
Keep current EVE-NG editions separate from legacy Community, and distinguish
Netoryx implementation from planned work. An undocumented feature is not an
unsupported feature. Published node limits are not measured capacity.

Review changed facts, edition names, cited links and mobile table navigation
before updating the comparison date. Do not infer guest-image redistribution
rights or an open-source license from a free price.

Netoryx progress and third-party documentation reviews have separate dates.
The 3 December 2026 update changes only Netoryx facts; the competitor review
remains dated 2 December 2026. A source change does not by itself prove a live
Pages deployment. Do not publish private Studio URLs or local host details.
