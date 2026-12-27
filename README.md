# ThreatLens

Find the known vulnerabilities your code can actually reach, and the smallest safe upgrade for each.

**Try it:** https://khushikhankhane9-dot.github.io/threatlens/

Most scanners list every known flaw in every package. ThreatLens also reads your code and works out which of those flaws it really leads to, so you know what to fix first.

## What it does

- **Scan a project** from a link, or try the built-in sample app
- **Reachability:** marks each flaw as reachable, unreachable or unknown
- **Upgrade planner:** choose upgrades and see what each one fixes
- **Check a package** before you install it
- **Your code:** looks for common security mistakes and passwords left in files
- **Attack replay, Time machine and What if:** see how a flaw could be reached, what was known on any day, and what a bad package could touch
- **Flaw guide:** explains each kind of flaw and how to close it

It works with JavaScript (npm) and Python (PyPI) projects.

## How to use it

Open the link above, or download `index.html` and open it in a browser. There is nothing to install.

Your files are read in your browser. Package names and versions are sent to public services, such as [OSV](https://osv.dev), to look up known flaws.

## Good to know

- The Team dashboard and AI answers need a separate ThreatLens server, which is not in this repository.
- The sample app contains old packages, unsafe code and a made-up password on purpose. Do not deploy it.
- No scanner finds everything. A clean result does not prove that a project is safe.
- Only scan projects you own or have permission to check.

## Built with

HTML, CSS and JavaScript in one file, with no libraries.
