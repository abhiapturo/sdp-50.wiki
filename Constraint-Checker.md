# The Constraint Checker

## What it is

The constraint checker is a Python tool that tests whether a self-consistency constraint written by a large language model (LLM) is correct. Our constraint generator asks Claude to derive the physical rules that a vesicle fit must obey. The checker is built into the same app. It takes the equations the generator wrote and tests each one against a model vesicle whose correct answers we already know (a synthetic vesicle has been built as we do not have actual data to work with yet). It reports which equations are right, which are close, which are wrong, which are true but useless, and which important ones are missing.

The checker does not check whether a fit's numbers are correct. A SAXS fit can match the measured curve closely and still describe a structure that cannot physically exist, for example a shell with more volume than its lipids could fill. The checker's job is to catch that: it tests whether a self-consistency constraint written by a large language model (LLM) correctly rules out impossible structures.

Our constraint generator asks Claude to derive the physical rules that a vesicle fit must obey; the checker is built into the same app. It takes the equations the generator wrote and tests each one against a model vesicle whose correct answers we already know. It reports which equations are right, which are close, which are wrong, which are true but useless, and which important ones are missing.

This document explains why the generator needs a checker, how the checker works, and why we designed it this way.
## Background

Our sponsor's research partners study vesicles, which are small hollow spheres made of a double layer of lipid molecules. They measure them with small-angle X-ray scattering (SAXS) and fit the resulting curve with a model in a program called SasView. The model we use, `core_multi_shell`, treats the vesicle as a water core surrounded by five shells: inner head groups, inner CH2 tails, a CH3 (methyl) layer in the middle, outer CH2 tails, and outer head groups. Each shell has a thickness and a scattering length density (SLD), which for X-rays is proportional to how many electrons are packed into a given volume.
<!-- Vesicle Images -->
<img width="300" height="170" alt="image" src="https://github.com/user-attachments/assets/df5c2ad2-8d2e-4377-9bbb-bcccfce47068" />
<img width="475" height="447" alt="Screenshot 2026-12-08 at 11 16 38 PM" src="https://github.com/user-attachments/assets/43a788bf-533d-43e3-aad7-3dd9644e6405" />

A fit can match the measured curve closely and still describe something that cannot exist. For example, the tail shells might have more volume than the lipid tails could fill. Self-consistency constraints are equations that rule out results like this. One of the simplest is tail volume closure: the number of lipids multiplied by the tail volume of one lipid must equal the total volume of the three tail shells. Others cover area, mass, electron density, and geometry.

Deriving these constraints by hand is slow, which is why our group is exploring LLM's as a method of generating them.

## Why the generator needs a checker

The constraint generator is a Streamlit app built by our team. The user uploads a SAXS data file and reference papers and describes the sample. Claude lists the measured values it needs, the user fills in any that are missing, and Claude then writes a bulleted list of constraints with equations and justifications.

That output is easy for a person to read, but the generator alone cannot tell the user whether it is correct. This matters for a few reasons.

**First, a wrong constraint can look just like a right one.** Suppose the model writes that the inner and outer layers contain the same number of lipids. That is reasonable for a flat membrane, but in a curved vesicle the outer layer has more surface area and holds more lipids. In our reference vesicle the numbers are about 20,577 inside and 24,096 outside. The equation is neat, the justification sounds sensible, and it is off by about 15 percent. This kind of mistake does happen: in our test runs, the generator applied flat bilayer equations from one of the reference papers to our curved vesicle.

**Second, a wrong constraint does more damage than a missing one.** The constraints are meant to guide the fit. If a bad equation is added, the optimizer will be pushed away from the correct structure while appearing to become more physical.

**Third, LLM output varies.** Asking the same question twice can produce different lists, so reading one good answer does not tell us how reliable the generator is.

**Fourth, we need a way to measure progress.** The generator's prompts are still being changed. Without a score, we can only say that a new prompt seems better. With one, we can count how many correct constraints each version produces and how many it misses.

Asking the same LLM to review its own answer would not solve this, because it could repeat the assumption that caused the mistake. We wanted a test that does not depend on the model's opinion.

## How the checker works

The main idea is to run each equation with numbers instead of judging how it is written.

The checker starts by building a synthetic vesicle. We choose a lipid, a temperature, a core radius, a lipid concentration, and the amount of water in the head groups, then calculate every shell thickness and SLD so that all of our known constraints are satisfied. Because we built this vesicle, we know every quantity in it, including ones a real experiment cannot see directly, such as the number of lipids in each layer.

The lipid and temperature are not fixed. When the checker runs on generator output, it reads the lipid name and temperature the translation step recovered from the sample description, and builds the reference vesicle from the nearest entry in our table of published lipid properties, provided that entry is within 10 degrees Celsius of the sample. The constraints are then tested against a vesicle made of the same lipid as the sample. If the sample names no lipid, or names one the table does not cover, the checker falls back to DMPC at 30 degrees Celsius. The core radius is 305 angstroms in either case. The fallback matters when reading results: a run that named no lipid was scored against DMPC whatever it was really about.

The checker then makes 15 broken copies. Each has one deliberate error:

| # | Broken vesicle | What it breaks |
| --- | --- | --- |
| 1 | Inner heads 30% thicker (`t1` x1.3) | Inner head shell volume |
| 2 | Outer heads 30% thicker (`t5` x1.3) | Outer head shell volume |
| 3 | Both tail layers 20% thicker (`t2`, `t4` x1.2) | Tail volume closure |
| 4 | Only outer tails 20% thicker (`t4` x1.2) | Tail volume, leaflet balance |
| 5 | Methyl layer 50% thicker (`t3` x1.5) | Tail volume, midplane position |
| 6 | Methyl SLD set to water | Electron count in the tails |
| 7 | Tail SLDs too dense (`sld2`, `sld4` = 10.2) | Hydrocarbon SLD upper bound |
| 8 | Outer head SLD off (`sld5` = 11.0) | Outer head hydration |
| 9 | Inner head SLD off (`sld1` = 11.0) | Inner head hydration |
| 10 | Methyl SLD below pure CH3 (`sld3` = 3.0) | Hydrocarbon SLD lower bound |
| 11 | Scale doubled | Mass balance |
| 12 | 5% of lipids shifted between leaflets | Equal area per lipid |
| 13 | Chains over-stretched (`Rm` moved 25 A out) | Chain length limit |
| 14 | Midplane inside the inner CH2 layer (`Rm` = `R2` - 2) | Midplane lower bound |
| 15 | Midplane past the methyl layer (`Rm` = `R3` + 1) | Midplane upper bound |

The last one exists only to separate two constraints that would otherwise share a signature; see the first evaluation level below.

In the broken copies, the quantities that a fit does not measure directly (`N_in`, `N_out`, `Rm`) keep the values they had in the correct vesicle. This mirrors what happens in a real fit, where the optimizer moves the shell parameters while a candidate lipid count stays where it was, and it is what makes the perturbations detectable at all.

Each constraint is put through three questions.

### Does it hold?

The checker calculates both sides of the equation on the correct vesicle and takes the difference between them as a fraction of the larger side. If that is less than 0.1 percent, the constraint holds. If they differ by less than 2 percent, it is marked `APPROX`, meaning that it is a reasonable approximation but not exact for a curved vesicle. Anything further off is normally marked `WRONG`. For an inequality, only a violation counts as a difference. 

There is one exception. Some equations are true only if we simplify the vesicle, for example by assuming that the middle layer contains nothing but CH3 groups or that both head layers hold the same share of water. These are reasonable modeling choices, but our default vesicle does not make them. We therefore build a second correct vesicle that does. An equation that fails on the first but holds on the second is marked `ASSUMES`, which tells the user that it depends on an extra assumption.

### Is it useful?

The checker evaluates the constraint on the 15 broken vesicles. If it never notices a problem, it is marked `VACUOUS`. "The radius is at least zero" is an example: it is true, but it would not catch any of our bad fits.

### Which constraint is it?

The checker records which broken vesicles the constraint catches. We call this set its signature. It is compared with the signatures of 13 constraints in our answer key. A match tells us which known constraint the LLM has probably found, and any answer key entry without a match is listed as missed.

A constraint that passes the first two questions is marked `OK`, even if it matches nothing in the answer key. If an equation cannot be evaluated, for example because it uses an undefined variable, it is marked `ERROR` and the reason is printed.

### Summary of verdicts

| Verdict | Meaning |
| --- | --- |
| `OK` | Holds on the correct vesicle and catches at least one broken vesicle |
| `APPROX` | Off by less than 2 percent; a reasonable approximation, not exact |
| `ASSUMES` | Fails on the default vesicle but holds on the simplified one |
| `WRONG` | Off by more than 2 percent on both correct vesicles |
| `VACUOUS` | True, but catches none of the 15 broken vesicles |
| `ERROR` | Cannot be evaluated, for example an undefined variable |
| `NOT CHECKED` | Cannot be written with the checker's variable list |

## The answer key

These are the 13 hand-derived constraints the checker compares against, as written in `reference_constraints.py`. `V1` through `V5` below are shorthand for the volume of each shell: `V1 = 4/3*pi*(R1**3 - radius**3)` and `Vk = 4/3*pi*(Rk**3 - R(k-1)**3)` for the rest. `SLD_h_dry` is shorthand for `r_e*n_e_h/v_h`, the SLD of a head group with no water in it.

| ID | Name | Type | Constraint |
| --- | --- | --- | --- |
| `V1` | Tail volume closure | volume | `(N_in + N_out)*v_t == V2 + V3 + V4` |
| `V2` | Inner head shell holds heads and water | volume | `N_in*v_h/(1 - phi_in) == V1` |
| `V3` | Outer head shell holds heads and water | volume | `N_out*v_h/(1 - phi_out) == V5` |
| `A2` | Equal area per lipid at both head/tail interfaces | area | `4*pi*R1**2/N_in == 4*pi*R4**2/N_out` |
| `D1` | Electron conservation in the hydrocarbon region | density | `sld2*V2 + sld3*V3 + sld4*V4 == r_e*(N_in + N_out)*n_e_t` |
| `D2lo` | Hydrocarbon SLDs not below pure CH3 | density | `min(sld2, sld3, sld4) >= r_e*9/v_ch3` |
| `D2hi` | Hydrocarbon SLDs not above pure CH2 | density | `max(sld2, sld3, sld4) <= r_e*8/v_ch2` |
| `D4in` | Inner head water: SLD route equals geometry route | density | `(SLD_h_dry - sld1)/(SLD_h_dry - sld_solvent) == 1 - N_in*v_h/V1` |
| `D4out` | Outer head water: SLD route equals geometry route | density | `(SLD_h_dry - sld5)/(SLD_h_dry - sld_solvent) == 1 - N_out*v_h/V5` |
| `G2` | Chains not over-stretched | geometry | `max(Rm - R1, R4 - Rm) <= l_max` |
| `G3a` | Midplane not inside the inner CH2 layer | geometry | `Rm >= R2` |
| `G3b` | Midplane not inside the outer CH2 layer | geometry | `Rm <= R3` |
| `M1` | Mass balance, needs absolute scale and known concentration | mass | `scale == conc*N_A/M*1e-24/(N_in + N_out)*4/3*pi*R5**3` |

The two hydration constraints, `D4in` and `D4out`, are the strongest checks in the set. Each compares two independent routes to the same quantity: how much water is in a head shell according to its fitted SLD, and how much according to its volume and the number of lipids in it. A fit can satisfy one route by accident, but matching both at once is hard.

## Connecting the checker to the generator

The main difficulty in linking the two programs is that the generator writes for people and the checker needs exact expressions. The generator returns text and LaTeX, and the LLM is free to choose its own symbols. One run might call the tail volume `V_t` and another `V_chain`, and a program cannot reliably tell that they mean the same thing.

We solved this with a translation step in `check_generated.py`. When the user clicks **Check constraints** on the app's results page, the program sends the generated text, the table of measured values, and the sample description to Claude Sonnet 5.5. Claude rewrites each equation using a fixed list of 39 variable names. The prompt also explains what common quantities mean in the five-shell model. For example, the number of lipids per vesicle is `N_in + N_out`, and the thickness of the hydrocarbon region is the sum of shells 2, 3, and 4. The API's structured output feature makes each constraint come back as JSON in a fixed shape: a name, the original equation as LaTeX, a flag saying whether it could be written in our variables, a left side, a relation restricted to `==`, `<=` or `>=`, a right side, and a note recording any substitution Claude made. The same call returns any numbers the text supplied for this sample and the lipid and temperature it names, which is where the reference vesicle and the published-value comparison get their inputs.

For example, tail volume closure becomes the left side `(N_in + N_out)*v_t`, the relation `==`, and the right side `4/3*pi*(R4**3 - R1**3)`. Here `N_in` and `N_out` are the lipid counts, `v_t` is the tail volume of one lipid, and `R1` and `R4` are the radii where the tail region starts and ends.

The 39 names are defined in `VARIABLES` at the top of `constraint_checker.py`, and the same list goes into the translation prompt so the two cannot drift apart. Lengths are in angstroms, SLDs in units of 1e-6 per square angstrom.

**SasView fit parameters (13).** `radius`, the water core radius; `thickness1` through `thickness5`; `sld1` through `sld5`; `sld_solvent`, the SLD of the solvent and the core; and `scale`, the volume fraction of whole particles.

**Convenience radii (5).** `R1` through `R5`, the outer radius of each shell. `R1 = radius + thickness1` and each one after that adds the next thickness.

**Known lipid and experimental quantities (13).** `v_h` and `v_t`, the dry head group and tail volumes per lipid; `n_e_h` and `n_e_t`, electrons per head group and per lipid in the tails; `M`, the molar mass; `l_max`, the fully extended chain length; `v_ch2`, `v_ch3`, `n_ch2` and `n_ch3` for the CH2 and CH3 groups; `conc`, the lipid mass concentration; `a0`, the area per lipid at the head/tail interface; and `v_w`, the volume of one water molecule.

**Unknowns that are not fit parameters (5).** `phi_in` and `phi_out`, the water fraction of the inner and outer head shells; `N_in` and `N_out`, the lipids in each leaflet; and `Rm`, the radius where the inner chains end and the outer chains begin.

**Constants (3).** `pi`; `N_A`, Avogadro's number; and `r_e`, the SAXS conversion factor 28.179 that turns an electron density into an SLD.

Anything the generator writes that cannot be expressed in these names is marked `NOT CHECKED`.

Claude is told to copy each equation exactly as written, even if it is wrong, because correcting a mistake would hide it from the checker. It does not decide whether anything is right. After the translation, every verdict comes from calculations on the user's computer. Statements that cannot be written with the listed variables are marked `NOT CHECKED` instead of being guessed at. Many of these are about the data or the measurement, not the structure of the vesicle.

The results appear below the generator's output, with the tested constraints first and the unchecked ones grouped at the end. Each constraint has a verdict, how far off it is, the equation the generator wrote, and the equation the checker tested. Showing both equations lets the user spot a translation mistake. The page also lists the known constraints that the generator missed and shows how many of the 15 broken vesicles the `OK` constraints catch together. The second number matters because several correct equations can cover a rule between them without any one of them matching it. The results can be saved to a file.

> **Screenshot needed:** the results page showing a few constraints with their verdicts, the original and translated equations side by side, and the missed-constraint list at the bottom. 

The checker also looks at the numbers. If the sample's lipid is in our table of published properties, at a temperature within 10 degrees of a tabulated one, any of twelve quantities the generator supplied, among them the area per lipid, the total lipid volume, the head and tail volumes, the electron counts and the molar mass, are compared with the published ones. Any that differ by more than 5 percent are flagged for the user to review. Nothing is rejected on this basis; the published value may simply not apply to the sample.

A second page, **Check saved output**, accepts text or a file saved from an earlier run. Our documentation puts the cost of a full generator run at about $1.30, so this lets us check the same output again without paying to generate it again.

## Design choices

**We test equations numerically instead of comparing them symbolically.** The same constraint can be written in many ways. The inner head shell rule can be solved for the shell volume or for the water fraction, and both are correct. A symbolic comparison would need to recognize every rearrangement. With numbers, both forms hold on the same vesicle and fail on the same broken ones. The cost is that a match is strong evidence, not a mathematical proof.

**We use a fixed vocabulary instead of letting the LLM name its variables.** This limits what it can express, but it makes every equation testable. The same list is used by the prompt and the checker, so the two cannot drift apart.

**We check the generator's finished output instead of changing how it writes.** We could have made the generator use our variable names from the start, but then we would be testing a different prompt from the one the user runs. Translating afterward leaves the generator's prompts alone and lets the two parts be developed separately. The cost is an extra step that can make mistakes.

**We use Claude Sonnet 5.5 for the translation.** A smaller model would cost less, but a translation mistake can make a correct constraint look wrong, so we chose accuracy over price. The model can be changed by setting `CHECKER_MODEL` in the `.env` file; the code carries a small price table so that it can report what each check cost, and that table will need updating as prices change.

**The checker has its own API key setting,** so its cost can be tracked separately from the generator's. It reads only `CHECKER_API_KEY`, never the generator's `ANTHROPIC_API_KEY`, although the two settings may hold the same key. It makes a call only when the user clicks the button. The reference papers and SAXS data are not sent again, which keeps the request small.

**We do not use Python's `eval` function.** It would run whatever text the LLM returned, including code that could read or delete files. We parse each expression with Python's `ast` module and allow only numbers, known variable names, basic arithmetic, and six functions: `sqrt`, `exp`, `log`, `abs`, `min`, and `max`. Everything else is rejected.

**We use broken vesicles as well as a correct one.** Checking only the correct vesicle would reward statements that are always true, and an LLM could score well with a list of trivial facts.

**We chose Python** because SasView's modeling library, the Bumps fitting library, and the generator are all in Python. The scoring makes no API calls, so the same translated equations always get the same result.

## The Code

`constraint_checker.py` contains the variable list, the safe evaluator, the vesicle cases, and the scoring. The main functions are `evaluate`, which calculates one expression; `residual`, which measures how badly a constraint is violated; `reference_cases`, which builds the correct and broken vesicles; `score_one`, which tests one constraint; and `score`, which compares a whole list with the answer key.

`reference_constraints.py` contains the 13 answer key constraints: three for volume, one for area, five for density, three for geometry, and one for mass. It also contains eight example constraints that we use to test the checker.

`check_generated.py` connects the checker to the generator. Its `translate` function makes the API call, `check` scores the result, and `check_values` compares measured values with the published table. It also holds the translation prompt, including the table of what common bilayer quantities mean in the five-shell model; each of those expressions is tested against the synthetic vesicle in `test_checker.py`, so a wrong one cannot sit in the prompt unnoticed. Failures that the user can act on, such as a missing or rejected key, a rate limit, or no internet connection, are raised as a `CheckerError` and shown as a plain sentence rather than a traceback.

`checker_ui.py` draws the results in Streamlit. It is used by the generator's `app.py` and by `pages/Check_saved_output.py`.

`derive_checkable.py` is a separate experiment for measuring how reliable the LLM is. It asks Claude to derive constraints directly in the checker's format several times, five by default. An answer key constraint counts as reliably found if at least half of the samples contain a match. It can also attach reference papers, so we can compare results with and without them.

`test_checker.py` contains 46 automated tests. They use a stand-in for Claude, so they need no API key and cost nothing.

The `reference` folder contains the vesicle equations and a table of lipid properties taken from published measurements.


Resources we used:

- SasView documentation for the `core_multi_shell` model: https://www.sasview.org/docs/user/models/core_multi_shell.html
- Python `ast` documentation, for safe parsing: https://docs.python.org/3/library/ast.html
- Claude API documentation, for structured outputs and PDF input: https://docs.anthropic.com/
- Wang et al., *Self-Consistency Improves Chain of Thought Reasoning in Language Models*, for the voting idea: https://arxiv.org/abs/2203.11171
