---
layout: post
title: "Which bug do you fix first?"
---

*AI made finding security bugs cheap. Fixing them still isn't.*

You have more bugs than you can fix this week. Some are in your own code, others in your dependencies or infrastructure. Which bug goes first?

There are two common answers. One is to rank the bugs and fix the worst first. The other is to skip the ranking and patch everything quickly.

You can't ship it all today, so something goes first.

The short answer: of the bugs that affect you, start with the ones that are actively exploited or easily could be. Then go by how severe a bug is in your setup, and start earlier on fixes that are slow to roll out. Some of those calls will be wrong, so write down the fact each one depends on, and look again if it changes.

## Finding got cheap

Both common answers were easier to live with when there were fewer bugs. Now AI finds them faster than ever, but fixing them properly is still hard. So deciding what to fix first matters even more. Any decision can be wrong, so assess carefully and plan for mistakes.

The numbers show the change. From January to September 2026, [72,812 CVEs were published](https://www.cve.org/About/Metrics), about twice as many as in the same months of 2025. In the third quarter, it was three times as many. [Most records don't say which tool found the bug](https://arxiv.org/pdf/2611.26601v1), so it's hard to tell how much of that is AI, but the timing fits.

Bug bounties are under the same pressure. On Immunefi, [submissions rose 136% in the first nine months of 2026, and unique valid findings doubled](https://immunefi.com/blog/company-announcement/immunefi-studio-the-all-in-one-research-suite-for-the-ai-era/). On HackerOne, [the backlog of valid, unresolved reports grew 131% in two years](https://www.hackerone.com/report/hacker-powered-security).

It's tempting to call this a spam problem and let AI handle it. That helps. AI can close duplicates and obvious junk, and the latest models can [confirm some bugs on their own](https://arxiv.org/pdf/2611.26601v1). But the number of real bugs is growing too, and confirming a bug doesn't fix it. Someone has to decide how much it matters, fix it and test the fix. Meanwhile, a real critical can sit in the same queue.

You can't just take the severity as given either, whether it comes from a report, a CVE or a blog post. It can be too high. In one study, [11 of 17 open source maintainers](https://arxiv.org/html/2409.07670v2) said they had received reports with overstated severity. Researchers and security labs have little incentive to rate a bug lower, because a higher rating may pay more, get read sooner, or bring more attention. Many also don't analyze the severity in depth, and that's fine. Severity can also be too low, because nobody has found the worst impact or the easiest way to exploit it yet. You know your system best, so you have to work out how much the bug matters there.

## Fixing is still hard

Fixing everything at once has a cost, which is why the order matters. If every bug is critical, someone picks what ships first, just without saying why. Here are ten reasons fixing is hard. They overlap, and one can make another worse. If you don't need convincing, skip to [How to decide](#how-to-decide).

### AI can't do it alone

AI can make fixing much faster. [Chrome's team](https://blog.google/security/chrome-stronger-with-every-update/) fixed 1,072 security bugs across versions 149 and 150, more than in the previous 23 versions combined, and LLMs now draft fixes for most vulnerabilities. But in the process Google describes, other agents review each draft and write tests for it, and developers review the result.

That review is real work. In [Anthropic's open source program](https://www.anthropic.com/research/oss-scanner-dec-2026), maintainers overhauled or replaced the AI patch in about a third of merged fixes. By Anthropic's own count, 15% of the AI patches merged unchanged had problems. The maintainers' own fixes did worse, though those may have been the harder bugs. Cantina looked at AI-written fixes already merged into open source projects, and [says that in 35% of them](https://x.com/cantinasecurity/status/2135510806486016272) the bug was still reachable or the fix had introduced a new one, though it hasn't published the data.

AI can't reliably check fixes for you either. When [four models reviewed 195 incomplete fixes](https://arxiv.org/abs/2612.05531), they correctly explained what was still wrong in only 66% to 78% of cases. Someone still has to understand the bug.

In a few months this section could be outdated, with AI writing fixes that are correct and complete. But most of the problems below will remain, because even a complete fix has to be tested and rolled out. And some bugs can only be fixed with a design compromise.

### You have to know you have it

You can't fix a bug in something you don't know you're running. It could be a transitive dependency, a component inside a product you bought, or a server that someone set up years ago and forgot.

Log4j is the best-known example. Log4Shell was disclosed in December 2021, and the first fix was out almost immediately. [An early Google count](https://security.googleblog.com/2021/12/understanding-impact-of-apache-log4j.html) found Log4j more than one level deep in over 80% of affected packages, most often around five levels down. Five years later, [about one in ten Log4j downloads is still a vulnerable version](https://www.sonatype.com/blog/five-years-later-known-log4shell-downloads-persist). Not everyone who downloads one is at risk, but it shows how long a known bug can stay around after the fix is out.

### Fixes can be incomplete

A report shows one way to trigger one problem. There may be other ways to trigger it, or the same mistake may exist somewhere else in the code. A fix that covers only what was reported leaves the rest open.

Django went through this in 2026. In August it [fixed a bug in GeoDjango](https://www.djangoproject.com/weblog/2026/aug/04/security-releases/) that could, in some cases, lead to RCE. In October it fixed a related one that [it said had been overlooked the first time](https://www.djangoproject.com/weblog/2026/oct/06/security-releases/). In December it had to close [yet another path](https://www.djangoproject.com/weblog/2026/dec/02/security-releases/), which could also lead to RCE, depending on the raster driver.

It also happens under pressure. With attackers already exploiting its software, PaperCut shipped a patch the same day it warned customers. [Researchers got around it within a day](https://labs.watchtowr.com/death-by-a-thousand-papercuts-papercut-pre-auth-rce-chain-and-patch-bypasses-wt-2026-0141-0144-cve-2026-82077-cve-2026-82078-cve-2026-81578/), and then got around the second patch as well. It took four releases in two weeks to fix everything they had found.

Attackers know this. Of 18 zero-days exploited in the first half of 2022, [Project Zero found](https://projectzero.google/2022/06/2022-0-day-in-wild-exploitationso-far.html) that at least nine were variants of bugs that had already been patched.

### A fix shows attackers where to look

Attackers can diff the two versions and see what changed. In October 2026, PHP patched a pair of critical [RCE bugs](https://www.php.net/news/2026-10-21-5/security-advisory-critical-remote-code-execution-vulnerabilities-update-now) known as PHP2Shell. Berkeley researchers later [tested AI agents on one of them](https://rdi.berkeley.edu/blog/cyberbingym-php2shell/). Given only the old and new binaries, the strongest model they tested built a working exploit against a test server.

Even with a complete fix, you're in a race to update. An incomplete fix is worse, because it points at the bug and leaves part of it open. [The researchers at watchTowr got around PaperCut's first patch](https://labs.watchtowr.com/death-by-a-thousand-papercuts-papercut-pre-auth-rce-chain-and-patch-bypasses-wt-2026-0141-0144-cve-2026-82077-cve-2026-82078-cve-2026-81578/) by studying what it had changed.

Blockchains run the same race, only slower. Cosmos Labs shipped a fix in August 2026 for Cosmos EVM, code that many chains share. The bug had been reported in April and wrongly judged unable to drain live chains, so the fix had been sitting in the public code since May. The release notes [mentioned security but not how urgent it was](https://github.com/cosmos/security/blob/main/communications/cosmos_evm_GHSA-7g4w-cg88-2cq2_post_mortem.md), and each chain had to coordinate its own upgrade. Eight hours later, a public pull request in another project spelled out the bug and how to exploit it. The first attack came 20 hours after the release. Within a week, six chains had been exploited. About $5.7 million in stolen tokens was sold.

### Fixes can break things

Any fix or mitigation is a change to your system, whether it's an OS patch, a library update or your own code. In November 2026, the team behind the UK Ministry of Justice's hosting platform had a WAF rule for a reported vulnerability ready within hours. Its tests passed, but [the rule clashed with one that existed only in production](https://runbooks.cloud-platform.service.justice.gov.uk/incidents/2026-11-25-duplicate-modsec-id-disruption.html). Users couldn't reach some services until the team rolled it back and deployed a corrected rule. The same month, the US intelligence chief [blamed an NSA network outage on patching PHP flaws](https://www.implicator.ai/us-tech-outages-ai-patch-rush/), although the agency itself called it scheduled maintenance.

Testing helps, but it takes time and doesn't always catch everything.

### Staying up to date can break things too

Routine updates can also change behavior you depend on. On a blockchain node that can be critical, because if some nodes start computing a different result from the rest, the chain can split. Bitcoin's chain split this way in March 2013. Version 0.8 had switched to a different database library, and [some older nodes rejected a block that the new ones accepted](https://github.com/bitcoin/bips/blob/master/bip-0050.mediawiki). The block needed more database locks than the old library was configured for. That limit had become a consensus rule without anyone noticing.

### Updating fast means trusting fast

A maintainer account that was likely compromised [pushed a malicious release of the Rust crate arrayref](https://blog.rust-lang.org/2026/08/20/supply-chain-attack-on-arrayref/) and yanked the recent clean versions. [Cargo's own warning](https://github.com/rustsec/advisory-db/issues/3161) about those versions then nudged people toward the malware.

Waiting a few days helps, but it conflicts with patching in hours. [Dependabot's answer](https://github.blog/changelog/2026-07-14-dependabot-version-updates-introduce-default-package-cooldown/) is to hold ordinary updates for three days and let security fixes straight through. That also makes the "security fix" label worth faking.

### Sometimes there's no patch

In May 2026, Palo Alto Networks warned that attackers were exploiting [a flaw in a login portal on its firewalls](https://www.rapid7.com/blog/post/etr-critical-buffer-overflow-in-palo-alto-networks-pan-os-user-id-authentication-portal-cve-2026-0300/) that let them take full control without an account. The first fixes were a week away, and others were planned for about three weeks out. Until then, customers were told to restrict access to the portal or turn it off.

End-of-life software and many embedded devices may never get a fix. Without a patch, all you have are mitigations like these. They have a cost too, so you have to rank them alongside the fixes.

### Some fixes can't be rolled out quickly

Even with a fix ready, you may need backports for every supported version, or updates for devices already in customers' hands.

Blockchains are even harder. A change to the consensus rules can split or halt the chain if too few miners or validators update in time. So it's usually set to start at a future block, and until then the bug is still there.

Smart contracts have a different problem. Some can't be changed at all, and others need a governance vote. Until the fix is live, a known critical can mean drained funds.

### Sometimes nobody tells you what's broken

On December 2, 2026, [the US government confirmed](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) that discoveries by AI companies affect "some cryptography currently in use", but said there was no immediate and widespread threat. The same day, [nine large tech companies](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) backed its call to move to post-quantum algorithms "as soon as possible".

No official statement says which algorithms are affected or what an attack would cost, so you're left guessing how fast to move. Waiting may leave you exposed, but replacing cryptography is a big change, and rushing it can break things.

## How to decide

[CISA's KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [EPSS](https://www.first.org/epss/) and [SSVC](https://certcc.github.io/SSVC/howto/deployer_tree) are a good place to start. KEV lists bugs known to be exploited, EPSS estimates how likely a published CVE is to be exploited in the next 30 days, and SSVC is a decision tree that tells you how fast to act. But the first two don't know your setup, and none of them weighs the fix: how long it takes to roll out, what it might break and whether it really closes the bug.

No process makes these problems go away, but a few principles can help you choose.

### Rush only when you have to

If a bug affects you and is actively exploited, or easily could be, act now. Fix it, or mitigate it and keep the fix on your list.

"Easily" means serious damage at low cost, without special access or unlikely conditions. If several bugs qualify, start where waiting is likely to cost the most.

Every other bug needs a deadline too, just one that leaves enough time to test the fix. Set it by how severe the bug is in your setup, and start earlier if the fix is slow to roll out. For maintained third-party software, that deadline can usually be your next routine update, so you don't need to rank every CVE, just spot the ones that can't wait.

### Look hardest where a mistake is expensive

You need a threat model before the bug arrives. Know what you can't afford to lose, such as customer funds or private data. Know which threat actors are likely to go after it, what they're capable of and how they would get in.

When a new bug comes in, check whether those actors could use it. Spend the most time where the damage would be large or impossible to undo.

Where a mistake would be cheap and easy to undo, don't overanalyze. Test the fix as usual and ship it.

### Judge the bug in your setup, not in the headline

Start with whether the bug reaches you at all. Check the version, the configuration, and whether untrusted input gets to the vulnerable code, including through your dependencies. "We don't use that function" is a guess until someone has looked.

Then judge the severity. High impact doesn't always mean high severity. Four things can lower it: the cost of running the attack, the access it needs, the conditions it depends on and how easily you can recover. A server takeover that needs admin access first may score lower. So may a crash that a restart fixes, unless the attacker can repeat it. If any of these is a guess, don't downgrade yet.

But overstating severity also has a cost. A false critical can take hours from a real one, push a rushed fix into production, and teach people to ignore the label. In 2023, NVD scored [a curl bug](https://daniel.haxx.se/blog/2023/08/26/cve-2020-19909-is-everything-that-is-wrong-with-cves/) 9.8 out of 10, though the project had fixed it four years earlier as an ordinary bug. NVD [later cut the score to 3.3](https://nvd.nist.gov/vuln/detail/CVE-2020-19909). If the worst case is only a guess, say so, but don't score it as proven.

Even if the score is fair, the announcement can mislead. It often leads with how popular the software is and what the worst case looks like. The conditions come later: a certain processor, a certain version, a feature your project may not even use, a separate exploit for each target. A bug in software with billions of installs may affect only a few of them. If yours is one, though, it's your emergency.

![Two-by-two chart of install base (dozens to billions) against share of installs affected (rounds to 0% to 100%). Small base, high share: all installs affected, both of them. Large base, high share: the hype is earned, billions affected. Small base, low share: one install affected, the reporter's. Large base, low share: billions of installs, dozens affected.](/images/which-bug-first/install-base-vs-share-affected.png){: width="600"}

Appropriate advisory volume, by install base and share of installs affected.

So read the announcement to the end and separate three things: what the public proof shows, what the researchers say they achieved, and what has to be true in your setup. For widely discussed bugs, sites like [tl;drCVE](https://tldrcve.com/) can save you some time. It explains who is affected and links its sources. It's a small project, so follow those links before you rely on it.

And don't lean too hard on "difficult to exploit". Memory corruption exploits often had to be reworked for each version and setup, but AI is changing that. In December 2026, [OpenAI described a model that adapts an exploit to its target while it runs](https://openai.com/index/dynamic-weird-machine-programming/). It was only tested on one NGINX bug, but the direction is clear. So "the exploit is hard to write" is a weak reason to wait. Better ones are that the damage would be easy to undo or that only admins can reach the bug.

### Look beyond the reported bug

A report usually shows one way to trigger one bug. Before you decide how much it matters, ask three questions.

**Can it be triggered another way?** The reported path may need a rare setting or an unlikely order of steps, while another entry point needs neither. Or it may be the easiest path, and closing only that one hides the bug instead of fixing it.

**Are there similar bugs elsewhere?** Check similar logic, similar components, other uses of the same API, and any code that relies on the same assumption.

**What if another assumption breaks too?** A bug may be harmless only because something else protects you, such as a login, a withdrawal limit or a check in another component. If another bug removes that protection, it stops being harmless. In one test, [a medium, a low and an informational finding](https://www.hackerone.com/blog/vulnerability-prioritization-ai-attack-chains) together gave access to a company's cloud credentials. AI makes such combinations much cheaper to find.

### Treat every decision as temporary

An assessment reflects only what's known that day. Later, someone finds a trick the original reviewers didn't know, and a minor bug becomes a working attack. Log4j's first fix left some setups exposed, and the remaining bug was scored 3.7, as a denial of service. Then researchers showed code execution, and [it became a 9.0](https://cert.europa.eu/publications/security-advisories/2021-067).

"Fix it later" can turn out to be wrong. Write down the fact your decision depends on, such as "it's only denial of service" or "it can't be reached from outside". If that fact changes, look again. Decide who is watching for that, and set a date to check again in case nobody notices.

Leave yourself time to act. If a fix takes weeks to roll out, starting when a working exploit appears is too late. Even if you decide to wait, have a fix or a mitigation ready for the bugs that would hurt most.

"Fixed" can be wrong too. Check that the fix removes the cause instead of blocking one input. Know how you would undo it. If you can't, test it harder before it ships. If the bug was already being exploited, check whether you were affected. A fix only protects you from that point on.

## The queue won't get shorter soon

The number of bugs being found may start to fall once most of the old ones are known. But new code brings more, and nobody knows when fixing will catch up with finding. Until it does, you have to decide what to fix this week.

Spend the most time where a mistake would be expensive, and plan for being wrong anyway.
