# Muhammad Abdullah Khan

I am a final-year Pharm-D student at Government College University Faisalabad in Pakistan, and I work on computational drug discovery and drug-safety data in Python. Most of my work combines molecular docking, molecular dynamics and careful benchmarking, and I try to report what my methods cannot show as plainly as what they can. Everything below is dry-lab work: it produces hypotheses that still need experimental testing.

I am looking for a research-based Master's place in computational chemistry, bioinformatics or cheminformatics, starting in 2027 or 2028.

## Projects

### Hepatic CD36 and vascular DPP-4: docking and molecular dynamics

[CD36-DPP4-Docking-MD](https://github.com/abdullah-pharmd/CD36-DPP4-Docking-MD) holds the code, structures, docked poses and simulation outputs behind my manuscript on human CD36 (PDB 5LGD) and DPP-4 (PDB 4A5S) at plasma pH 7.4. The manuscript was submitted to *In Silico Pharmacology*, resubmitted on 10 December 2026, and has no editorial decision yet (status as of 22 December 2026). I screened 24 gliptins, plant compounds and crystallographic controls with AutoDock Vina 1.2.7, checked the binding-site protonation states with PROPKA 3.5, and followed eight complexes through 50 ns of explicit-water OpenMM simulation each, 400 ns in total, with one run per complex and no replicates.

The most useful result is an honest one. On a set of 60 PubChem DPP-4 compounds, Vina separated actives from inactives with a ROC-AUC of 0.686, but ranking the molecules by how few rotatable bonds they have, a check I added after the fact, did better, at 0.787, so the docking score should not be read as a binding-specific signal. On a separate set of 26 PubChem CD36 compounds, the strict split (7 actives against 10 inactives) gave an AUC of 0.614 with a 95% interval of 0.300 to 0.886, which includes 0.5, so that benchmark does not validate the CD36 docking arm. Redocking the crystal ligand into DPP-4 reproduced its pose within 0.780 Å, while redocking palmitate into CD36 did not (3.098 Å).

To re-run it, clone the repository, install `requirements.txt` together with OpenBabel and AutoDock Vina 1.2.7 as the README describes, and run `python protocol_b_hepatic_cd36_dpp4/04_reproduce_submitted_figures_and_tables.py`, which rebuilds the manuscript's nine figures, six tables and supplementary workbook. The molecular dynamics inputs and the Colab notebook are in `protocol_b_hepatic_cd36_dpp4/colab_md/`.

### DDI-Tool: an educational pharmacokinetics and interaction calculator

[DDI-Tool](https://github.com/abdullah-pharmd/DDI-Tool) is a Streamlit app that calculates doses for four drugs where small errors matter (gentamicin, vancomycin, digoxin and phenytoin), estimates kidney function with the Cockcroft-Gault equation, and looks up six drug-interaction pairs. It is a teaching prototype, not clinically validated, and not for patient care.

On 14 textbook cases held back from development, the code tagged v0.2.0 landed within 2% of the textbook answer in 8 of the 13 cases that could be evaluated (61.5%); the fourteenth case checks that a child's age is rejected. Those cases come from the same textbook as the development cases, so the test is circular, and the README says so. Three of the five misses traced to two bugs, a weight rule in the kidney-function equation and a missing salt factor, which I have since fixed. Two cases still fail, and the README lists them. Its test suite runs automatically on GitHub Actions.

To re-run it, use Python 3.12 and a full `git clone` with tags, because the benchmark reads the repository's history. Install `requirements.txt`, then run `pytest -v` and `python scripts/evaluate_heldout_benchmark.py`, or start the app with `streamlit run app.py`.

Cite it with DOI [10.5281/zenodo.25153003](https://doi.org/10.5281/zenodo.25153003).

### OpenADMET × OpenBind Blind Challenge 1

Inside the CD36 repository, `openbind_challenge1_v2/` holds my entry to a blind pose-prediction challenge on the Zika virus NS2B-NS3 protease, built on Boltz-2 co-folding with PoseBusters checks. On the final leaderboard it reached a 47.5% pose success rate (190 of 400), with 398 of 400 poses passing PoseBusters validity, and ranked 44 of 56 entries (51 teams and 5 organiser baselines; leaderboard read on 22 December 2026).

### In progress

I also work with FDA adverse-event reports (FAERS) on drug-safety signals for newer diabetes and obesity drugs. That code is not public yet and will be released once it has been checked end to end.

## Tools I use

Python with RDKit, OpenBabel, AutoDock Vina, PROPKA, PyMOL, OpenMM with OpenFF Sage and AmberTools, MDTraj, pandas and SciPy, Streamlit for small apps, pytest and GitHub Actions for testing, and Google Colab for GPU runs.

I use AI coding assistants to help write and refactor code and documentation. I check the results against the output files myself, and each repository says where AI help was used.

## Contact

- Email: abdullah.khan.pharmd@gmail.com
- ORCID: [0009-0009-8867-6526](https://orcid.org/0009-0009-8867-6526)
- LinkedIn: [linkedin.com/in/abdullahpharmd](https://www.linkedin.com/in/abdullahpharmd)

I am happy to run a small docking or simulation pilot for a research group that wants a second look at a target. Please write to me by email.
