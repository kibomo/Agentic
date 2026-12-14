# AI Data Checks for Small Organisations

If a charity uses an AI assistant to file a case summary, can staff tell whether it went to an approved system? This browser demo shows how to check the destination recorded in an event and what to do when that information is missing.

## Try it

Download [docs/index.html](docs/index.html) and open it in your browser. Pick a fictional case and click **Check destination**. It works offline and needs no account, install or API key.

| Case | Recorded destination | Result |
| --- | --- | --- |
| A | Approved case system | Pass |
| B | Unapproved external storage | Policy violation |
| C | No recorded destination | Needs review |

The demo checks the recorded destination against a short list of approved systems and explains its decision. All three cases are fictional. It doesn’t connect to a real AI assistant or case system, verify delivery, or block traffic. If there’s no recorded destination, someone still needs to check what happened.

If you work with charity case records, I’d like to know what evidence you’d need to resolve the third case. Please use fictional examples only.
