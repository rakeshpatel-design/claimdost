# ClaimDost

**Scan at the hospital desk. Understand the claim. Cover the whole family.**

An AI helper for health insurance claims in India. A family scans a QR at the hospital desk and says where they are: being admitted, getting discharged, or dealing with a claim that was cut. Add a policy and a hospital bill, and ClaimDost shows what is likely covered, what you may pay and which papers are missing, in English, Hindi or Marathi.

Built for the Paytm Build for India AI Hackathon, Mumbai, December 2026.
Team: **Euphoria**  
Theme: **4. Insurance: from afterthought to default**

- **Live prototype:** https://rakeshpatel-design.github.io/claimdost/
- **Demo video:** [ClaimDost_Demo.mp4](ClaimDost_Demo.mp4) (uses saved example answers)
- **One-page pitch:** [ClaimDost_Pitch.pdf](ClaimDost_Pitch.pdf)

## What it does

- Shows the room rent limit at admission, before the family chooses a room
- Reads policy wording and a hospital bill, as text, photo or PDF
- Marks each bill line as covered, partly covered, not covered or unclear
- Shows the policy clause behind every answer
- Lists the papers you have and the papers you still need
- Answers questions about the policy
- Checks an insurer's deduction letter and drafts a query
- Asks who at home has no cover and lists what to check before choosing cover for them
- Works in English, Hindi and Marathi, and can read the result aloud

## Try it

1. Open the live prototype above, or download `index.html` and open it in Chrome.
2. Choose **Show saved example** to see a finished result. It needs no key and is clearly marked as not live.
3. For live AI, get a free Gemini API key at https://aistudio.google.com/apikey, paste it into the page and choose **Check my claim**.

There is nothing to install. The key stays in the open tab and is sent only to Google. Never commit a key to this repository.

## How AI is used

AI does the central job: it reads the papers, matches each bill line to a clause and explains the result. Without AI, only the saved example works.

Two checks are done in code and not left to AI:

| Risk | Check |
|---|---|
| AI invents a clause | The page searches for the quoted words in the policy text. If they are missing, the line is marked unclear, is not counted as covered, and the page suggests asking an expert. |
| AI adds up wrongly | All totals are calculated in code. |

The quote check needs the policy as text. For a photo or PDF, the page asks the user to compare the clause with the paper.

## Limits

- This is a prototype. Results are estimates, and the insurer makes the final decision.
- The insurer, hospital, patient, policy and bill in the sample are made up.
- Do not add real medical papers. Google may use free-tier data to improve its products.
- The hospital QR step is simulated. The page opens as if the QR was just scanned.
- It does not sell or recommend any insurance plan.
- It is not connected to any insurer, hospital or Paytm system.

## Built with

HTML, CSS and JavaScript in one file, and the Gemini API (`gemini-3.8-flash`, with `gemini-3.5-flash-lite` as a backup).

## Author

Rakesh Patel, UX and Product Design Lead, Mumbai
https://rakeshpatel.framer.website

Designed and built with help from Claude. Not affiliated with Paytm or any insurer.
