# Triagent: an agent that sorts user feedback

[中文](README.md)

User feedback arrives mixed together: bugs, feature requests, how-to questions, and problems that someone has already reported. Triagent sorts each message, looks for duplicates and writes a ticket. A person confirms before anything is submitted.

Built with Dify. The knowledge base holds 325 public Dify issues and 27 pages of its help docs.

## Who decides what

| Step | Decided by | Why |
| --- | --- | --- |
| Sort the message, look for duplicates | AI | People describe the same problem in many ways |
| Check the issue number | Code | AI can invent a number, so it must be in the search results |
| Urgency | Code | The AI only collects the facts; fixed rules set the level |
| Is it the same problem? | User | If the AI is wrong, it becomes a new ticket. The same route is set for when nobody answers, but it is not tested yet |
| Submit the ticket | Person | Nothing is sent without a check |

## Test results

| Test | Before | After |
| --- | --- | --- |
| 38 new questions | 84% | 92% |
| 146 earlier questions | 90% (two runs) | 92% (one run) |

- The result on the earlier questions is about the same. Their mistakes guided the changes, so 92% is not a score on unseen questions.
- False duplicates rose from 2–3 to 5 out of 35. Stricter wording barely helped, so the user now confirms each match.
- Adding symptoms and error text to the past issues did not clearly improve duplicate detection: 71 of 76 found (70 before), with 2 and 4 false duplicates in two runs (4–5 before). The added text is shown to the user when they confirm a match.
- The questions were rewritten from real issues or written by AI, not collected from live users.

The full test results and the [change log](CHANGELOG.md) are in Chinese.
