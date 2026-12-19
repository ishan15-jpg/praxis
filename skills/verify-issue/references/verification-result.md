# Verification result template

Return one result per verification attempt. Use full commit SHAs. If a commit could not be verified, label the supplied SHA as unconfirmed or record it as unknown. Include concise evidence or accessible links and omit sensitive values.

```markdown
## Pre-PR verification result

- **Repository and issue** [GitHub owner/repository and issue URL]
- **Candidate commit** [Full SHA checked, unconfirmed supplied SHA, or unknown]
- **Intended PR base** [Branch or ref and full SHA checked, unconfirmed supplied SHA, or unknown]
- **Verdict** [Pass, Fail, or Blocked]

### Gate evidence

| Gate reached | Check or command | Outcome and evidence |
| --- | --- | --- |
| [Gate] | [Command or manual check] | [Observed result, evidence link if useful, or reason it was inapplicable] |

### Decision details

[Use the matching verdict instructions below.]
```

- **Pass** requires confirmed candidate and base SHAs and a pass for every applicable required gate. Map each acceptance criterion to its observed evidence.
- **Fail** identifies the first failed gate, the affected criterion or rule, expected and observed behavior, and a reproduction command or steps.
- **Blocked** identifies the first blocked gate, the specific missing prerequisite or inconclusive evidence, and what is needed to resume.

The implementer may use a pass only for the named repository, issue, candidate SHA, and base ref and SHA. Carry the relevant evidence into the PR summary. Request a fresh result when the candidate or intended base changes.
