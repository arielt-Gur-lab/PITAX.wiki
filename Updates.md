# Updates

Screenshots of recent PITAX UI changes. The GitHub README shows the **home window** only; update shots live here.

## v3.12.0 — SangerQC 0.5.0 default site engine

Assay → **Advanced trimming defaults**: Modified Mott trim + SangerQC 0.5.0 independent-apex site engine as software defaults. Legacy v1 and opt-in v2 morph-v2.2 remain selectable. Advanced Mott / apex / quarantine thresholds are editable.

![Assay settings — SangerQC 0.5.0 default trim and site engine](images/assay_sangerqc_050_settings.png)

- Engine id: `sqc050`
- Default trim: `modified_mott` (Assay/UI); legacy projects without `trim_method` still fall back to `signal_collapse`
- Whole-read quarantine: `FAIL_COMPLEX_TRACE` (≥30 flagged sites and ≥8% of trimmed length)

## Home window (reference)

For the landing / Upload shell shown on the repository README:

![PITAX home window](images/pitax_home.png)
