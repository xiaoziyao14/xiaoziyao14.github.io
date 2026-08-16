# Ziyao (David) Xiao — Analyst Workpapers

Personal site: six end-to-end financial and business analyses, each with its
method, findings and stated scope.

**Live at [xiaoziyao14.github.io](https://xiaoziyao14.github.io)**

| | |
|---|---|
| Zoom FY2026 FP&A | Budget → variance → reforecast → scoring, under an information cutoff enforced in code |
| Product portfolio & pricing | Margin, channel pricing and inventory capital across 121,317 order lines |
| Consumer credit risk | WOE/logistic scorecard on 2.26M loans, PSI/CSI monitoring, cutoff simulation |
| Complaint routing | 8.18M complaints re-framed into ten operational queues and sized against capacity |
| Vulnerability prioritisation | 47,045 live CVEs reduced to a critical queue of eight |
| Meme episode screener | Duke Fuqua capstone, led as a five-person client engagement |

## Build

There is no build. The site is a single self-contained `index.html` — CSS and
JS inlined, no dependencies, no external requests. Routing is hash-based, so
every page works from a plain static host.

```
index.html        the whole site
MAINTAINING.md    editing notes: tokens, chart scales, adding a project
```

To preview locally, open `index.html` in a browser, or:

```bash
python3 -m http.server 8000
```

## Contact

xiaoziyao14@gmail.com · [LinkedIn](https://www.linkedin.com/in/ziyao-david-xiao-36487a335)
