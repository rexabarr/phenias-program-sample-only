# Phenias Program (sample site)

One-page marketing site for **Phenias Program, powered by Catan Strategy Group**: software that finds Harris County single-family homes valued above similar homes, prices the tax at stake, and gives licensed agents the numbers for a protest.

Plain static page, no build step: `index.html` (CSS and script inline, fonts from Google Fonts). The homes in the "proof" section are made up and stamped as samples.

## Live link

After GitHub Pages is switched on (Settings, Pages, Source: "Deploy from a branch", Branch: `main`, Folder: `/ (root)`), the site is at:

https://rexabarr.github.io/phenias-program-sample-only/

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server 8000` here and visit http://localhost:8000.

## Before it goes in front of customers

- **Contact details:** the phone number is the one provided, and `catansg.com` is assumed from the email domain. Change both in the Contact section if wrong.
- **Legal wording:** the "For agents" section and its TDLR note come from summaries of Texas Occupations Code ch. 1152. Have TDLR or a lawyer confirm it, including whether an evidence-building tool makes the vendor a consultant.
- **Status labels:** Evidence sheet and Owner intake are marked "In development" because they are not built yet. Change the label when they ship.
- **Sample homes:** every home, comparison home and number in the "proof" section is made up. The page works out the adjusted values, median, gap and yearly tax itself from the raw figures in the `HOMES` list in `index.html`, so edit those to change the example. Do not swap in real owners' homes without thinking through privacy.

## Where the headline figures come from

HCAD public data files, tax year 2026, single-family homes (state class A1):

| Figure | How it was worked out |
|---|---|
| 1,157,624 homes | Single-family accounts in `real_acct.txt` |
| 63% never protested | 732,768 of those homes have no record in `arb_protest_real.txt` |
| 84% won a lower value | Of single-family protests filed by an agent and decided in 2026, the share whose final appraised value was below the noticed value (`arb_hearings_real.txt`) |

Re-run these when HCAD posts 2027 values in April.
