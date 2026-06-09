# fieldi

**Vietnamese-first open field component library**  
Inspired from XLSForm baseline + reusable permutations. Aim to become a single source of truth for standardized form fields in Vietnam.

---

## 🌟 Why this hub exists

As a Product Manager, I (@bbinarygo) faced the pain points of reinventing the same fields (full name, Vietnamese address hierarchy, CCCD validation, gender/ethnicity choices, etc.) while working for different companies.

**fieldi** solves that by providing:

- **Neutral baseline** field types (exactly as defined in the official [XLSForm](https://xlsform.org/en/) specification)
- **Vietnam-optimized permutations** inside each baseline
- **Tool-agnostic** design: XLSForm is only the reference format. JSON Schema + metadata is what developers actually use.
- **Single source of truth** — Build for everyone.

No more thinking. Just use us as the reference and build.

---

## How it works

- **Baseline** = Core XLSForm field type (`input`, `select_one`, `select_multiple`, …)
- **Permutation** = Vietnam-specific variant inside that baseline (e.g. `full_name_vn`, `separate_ho_ten_dem_ten`, `address_full_cascading`, …)

Each baseline lives in its own JSON file and contains all approved permutations.
