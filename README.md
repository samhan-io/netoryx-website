# Netoryx project website

Static English presentation and documentation-based feature comparison for
Netoryx, an early-stage network lab project by Samhan.

## Content

- Project vision and the implemented offline Rust validator.
- A sourced comparison with PNETLab and current EVE-NG editions.
- Planned runtime, browser experience and fresh-Linux/ISO/OVA/QCOW2 delivery.

The Netoryx application is a separate repository. Its current implementation is
proposed in [pull request 21](https://github.com/samhan-io/netoryx/pull/21), which
requires repository access. This website does not contain application code,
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
