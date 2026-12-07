# **2026 Q4 Alpha-Omega**

## **Overview**

Earlier this year, Alpha-Omega launched the Security Engineer in Residence (SEiR) program, funding 26 engineers across 11 ecosystems to use AI to improve critical project security and help maintainers manage growing vulnerability volumes. That investment paid off during PHP2Shell, enabling Volker Dusch to spend more than two months coordinating finders and PHP engineers through the release.

Our funding is also helping Drupal handle a 13x surge in security advisories, Apache scan 290 packages, and CPAN publish more CVEs in a month than it did in all of 2025\. We've extended the SEiR program another six months, welcomed Citi as its first dedicated funder, and will be seeking additional funders over the next two months.

OSTIF announced completion of four audits we funded (vLLM, Mbed TLS, io\_uring, and LangChain). The Eclipse Foundation shipped trusted publishing for Open VSX and for SBOMs, and Packagist started work on artifact integrity. We also met with ENISA and about 30 EU member state representatives, and held a roundtable at Open Source Summit EU in Prague.

### **Security Engineer in Residence program**

We've funded six-month security engineer roles at major foundations and ecosystems so the expertise and relationships are in place before a serious report arrives. Some results from the first cohort:

* **PHP**: Calif and OpenAI reported the root cause of PHP2Shell on August 11, and Wiz and OpenAI found more attack vectors over the following weeks ([timeline](https://therecord.media/php-foundation-statement-critical-vulnerabilities)). Volker Dusch, the PHP Foundation's SEiR, coordinated the response from then until release. He held daily calls with the OpenAI and Wiz security teams, worked with Debian, Red Hat, Ubuntu, and WAF vendors, and helped validate backports as far back as PHP 5.6. PHP released fixes on October 21, a day early because the CVE IDs had leaked, and received more than 200 new reports the following week. The team built a duplicate-detection tool ([TAMIS](https://github.com/php/tamis)) on our harness and expects it to save more than 100 hours of triage ([case study](https://alpha-omega.dev/blog/case-study-how-phps-security-engineer-in-residence-helped-coordinate-the-php2shell-response/)).  
* **Drupal**: The Drupal Security Team published 256 advisories in five months, more than in the previous 30 months combined. They went from about 8 a month to 28 in June, 74 in September, and 106 in October. The team has credited 134 reporters since June, compared to 68 in all of 2025\. SEiRs took part in 87% of the advisories and reported or fixed 43 of them. Contributors landed six hardening changes in Drupal core, and Triagebot flags about 20% of new reports as probable duplicates ([results](https://alpha-omega.dev/blog/256-advisories-in-five-months-results-from-the-drupal-ai-security-initiative/), [Drupal Association](https://www.drupal.org/association/blog/in-the-open-security-in-the-age-of-ai)).  
* **Perl/CPAN**: We funded the [April Task Force](https://security.metacpan.org/2026/07/15/april-task-force-announcement) with a \$250,000 grant (May to November) to strengthen the CPAN Security Group's CNA workflow and work down its vulnerability backlog. The CNA published about 40 CVEs a month in August and September, then [96 in October](https://lists.security.metacpan.org/cve-announce/dates/2026/10/) and 90 in November. It published [47 in all of 2025](https://security.metacpan.org/2026/01/31/CPANSec-Retrospective-2025.html). The task force will publish a final report as the term closes ([Perl fundraising update](https://alpha-omega.dev/blog/this-week-in-perl-fundraising/)).  
* **Node.js**: Node.js piloted the OpenJS CNA API and now issues its CVEs through the OpenJS CNA, starting with a November security release that covered 16 CVEs. The CNA has issued 177 CVEs so far in 2026, up from 3 in 2025 ([OpenJS](https://openjsf.org/blog/nodejs-issues-its-cves-through-openjs-foundation)). Ulises Gascón, the OpenJS Foundation's SEiR, also published v2026-10 of [The Maintainer's Guide to GitHub Security Advisories](https://alpha-omega-security.github.io/maintainers-security-advisory-guide/) for maintainers handling their first advisory ([introduction](https://alpha-omega.dev/blog/so-you-got-your-first-ghsa-dont-panic/)).  
* **Apache**: The ASF scanned 230 repositories over three days in August. Scans anchored on a threat model (generated with our threat-model skill and reviewed by ASF Security) cost about a fifth less than unanchored ones. 75 PMCs covering more than 180 repositories have signed up for threat modeling, and the ASF plans to offer self-serve scanning next ([ASF write-up](https://alpha-omega.dev/blog/security-scanning-at-foundation-scale/)). Al Jazeera [reports](https://www.aljazeera.com/news/2026/10/30/why-ai-could-threaten-much-of-the-worlds-digital-infrastructure) the ASF now scans 290 packages.  
* **Rust**: Jacob Finkelman, the Rust Foundation's AI SEiR, [wrote about](https://alpha-omega.dev/blog/reducing-slop-llm-reports-by-documenting-your-projects-intended-use-case/) how documenting a project's intended use case and generating a threat model cuts down on LLM reports that describe misuse.

Drupal's main takeaway matches what we're seeing elsewhere: maintainers are now limited by how fast they can triage reports, review fixes, and ship releases. PHP and Drupal both use tooling to flag duplicate reports.

PHP2Shell landed the same week as a CA key exposure, malicious LiteLLM packages on PyPI, and critical flaws in Plex and GitLab. We wrote about it in [That Was Quite the Week](https://alpha-omega.dev/blog/that-was-quite-the-week/), which ends with a call to action for organizations that depend on open source and points them to OpenSSF guidance and tools.

### **Audits and kernel hardening**

OSTIF announced completion of four audits we funded this quarter:

| Project | Auditor | Findings with security impact | Also delivered |
| ----- | ----- | ----- | ----- |
| [LangChain, LangGraph, and LangSmith](https://alpha-omega.dev/blog/langchain-audit-complete/) | X41 D-Sec | 15: 2 high, 12 medium, 1 low | Review of 70 CI/CD workflows across langchain-ai |
| [io\_uring](https://alpha-omega.dev/blog/io_uring-audit-complete/) | X41 D-Sec | 5: 2 high, 2 medium, 1 low | Threat model and improved Syzkaller coverage of io\_uring |
| [Mbed TLS](https://alpha-omega.dev/blog/mbed-tls-audit-complete/) | Quarkslab | 5: 1 high, 1 low, 3 informational | Architecture review of the 3.x to 4.0 split, tooling improvements |
| [vLLM](https://alpha-omega.dev/blog/vllm-audit-complete/) | X41 D-Sec | 5: 1 critical, 4 high | Threat model, 15 findings without direct security impact, fuzzing and API test review |

* **vLLM**: X41 found a critical authentication bypass in vLLM's OpenAI-compatible API server ([CVE-2026-48746](https://nvd.nist.gov/vuln/detail/CVE-2026-48746), CVSS 9.1), which the vLLM team fixed in 0.22.0. The root cause is [BadHost](https://www.secwest.net/starlette) (CVE-2026-48710), a Starlette bug that affects many Python AI tools. It went public in May, and Starlette 1.0.1 has the fix.  
* **eBPF**: With our grant to the eBPF Foundation, Bootlin added KASAN support for JIT-compiled eBPF programs on x86\_64, so the kernel can catch invalid memory accesses that the verifier misses. Kernel maintainers merged the patches in September, and Bootlin expects them to ship in Linux 7.4 ([write-up](https://alpha-omega.dev/blog/a-safety-net-for-ebpf-adding-kasan-support-to-jited-programs/)).

### **Package registries and supply chain**

Several of our grant recipients shipped registry and supply chain work this quarter, much of it built on OpenSSF guidance and projects:

* **Open VSX**: The Eclipse Foundation shipped trusted publishing for GitHub Actions, with GitLab next. They followed the OpenSSF guide [Trusted Publishers for All Package Repositories](https://repos.openssf.org/trusted-publishers-for-all-package-repositories) ([blog](https://alpha-omega.dev/blog/fewer-keys-under-the-doormat-why-trusted-publishing-matters-for-open-vsx/)).  
* **Packagist and Composer**: We funded five phases of artifact integrity work: immutable artifact storage, Sigstore signatures and build provenance attestations, API token security, Trusted Publishing infrastructure, and a publishing workflow. The team has merged the groundwork and will post quarterly updates ([plan](https://alpha-omega.dev/blog/artifact-integrity-for-packagist-and-composer/)).  
* **Eclipse Foundation**: Projects can now upload SBOMs to the Eclipse SBOM Registry straight from CI using workload identity, with no long-lived keys. It works from GitHub Actions, GitLab, and Eclipse-hosted Jenkins through a new open source Project Identity Authority, which our grant funded along with its registry integration ([announcement](https://alpha-omega.dev/blog/trusted-publishing-for-sboms/)).  
* **Rust**: With our funding, the Rust Foundation brought on Cargo team member Arlo Siemsen as Distribution Engineer to add TUF-based verification and mirroring to Cargo and rustup ([introduction](https://alpha-omega.dev/blog/meet-arlo-siemsen-distribution-engineer-for-the-rust-supply-chain/)).  
* **crates.io**: With partial funding from Alpha-Omega, the Rust Foundation is running a trial that scores each crate for likely malware as it's published and sends the high scorers to a person for review. It makes no automated takedowns. In its first eleven days the scanner scored 135,548 crate files; at a threshold of 0.7 it flagged 15 crates, four of which were true positives. The Foundation plans a false-negative evaluation in January and expects to seek sponsorship in early 2027 if the trial shows value ([early results](https://rustfoundation.org/media/needles-haystacks-and-numbers-between-0-and-1/)).  
* **Python**: Mike Fiedler and Seth Larson published a [guide](https://alpha-omega.dev/blog/de-fanging-dangerous-triggers-in-github-actions-across-an-organization/) to auditing and blocking risky GitHub Actions triggers across an organization, ahead of GitHub's planned December change to block `pull_request_target` by default.  
* **Hex**: The Hex team resolved the relevant findings from its first comprehensive external audit (funded through the Erlang Ecosystem Foundation), including five issues with CVEs ([case study](https://alpha-omega.dev/blog/securing-hex-how-alpha-omega-helped-strengthen-a-package-ecosystem-with-15-billion-downloads/)).  
* **Perl/CPAN**: The April Task Force is also working to improve CPAN's maturity against the OpenSSF Principles for Package Repository Security.  
* **Abandoned dependencies**: Andrew Nesbitt re-measured critical packages six months after his first study and found 421 repositories that had been dormant, dead, or unknown are active again. The share of their commits that disclose AI assistance went from 3.3% to 7.9%. Advisory databases took a median of 38 days to review advisories from repositories that were inactive in May, compared to 11 days for active ones ([Weekend at Bernie's II](https://alpha-omega.dev/blog/weekend-at-bernies-ii/)).

### **Tools and guidance**

Our public tools continue to see adoption:

* **Threat-Model**: The ASF uses [threat-model](https://github.com/alpha-omega-security/threat-model) to anchor its scans, [Apache Magpie](https://magpie.apache.org/docs/security/security-model-preparation/) integrates it into its security model skills, and the Rust Foundation wrote about its utility in [Reducing slop LLM reports by documenting your project's intended use case](https://alpha-omega.dev/blog/reducing-slop-llm-reports-by-documenting-your-projects-intended-use-case/).  
* **Harness**: The PHP team built TAMIS on our harness and contributed features back.  
* **Guides**: We host The Maintainer's Guide to GitHub Security Advisories in our GitHub organization, alongside our earlier guide for AI-assisted finders.
* **PQ Atlas**: We've added [PQ Atlas](https://alpha-omega-security.github.io/awesome-post-quantum-support/), a searchable, community-maintained catalog of post-quantum cryptography support in open source. It links projects, versions, algorithms, and protocol integrations to supporting sources, helping maintainers and adopters understand where support exists and what its limits are. The catalog distinguishes algorithm APIs from protocol integrations and released support from prototypes. It is currently a pre-release undergoing validation, not a deployment recommendation or assurance of security.

### **Policy and community**

* **ENISA**: Alpha-Omega met with ENISA and about 30 EU member state cybersecurity representatives in September to discuss the program, how we see current trends, and how it relates to [Akrites](https://www.linuxfoundation.org/press/linux-foundation-and-industry-leaders-launch-akrites-to-defend-critical-open-source-software-against-ai-enabled-cyber-threats). The context is the EU [Action Plan on Cybersecurity and Artificial Intelligence](https://digital-strategy.ec.europa.eu/en/library/eu-action-plan-cybersecurity-and-artificial-intelligence) (Key Action 6, a pilot Critical Open Source Resilience Campaign led by ENISA). The conversation went well, and we attended a virtual follow-on workshop in November with EU members and open source stakeholders.  
* **Roundtable**: Alpha-Omega held a roundtable at Open Source Summit EU in Prague, with members of our SEiR community and invited guests for a half-day discussion ([writeup from Mirko](https://alpha-omega.dev/blog/securing-open-source-together-highlights-from-our-alpha-omega-roundtable-at-oss-eu-2026/)). Attendees came from Apache, Erlang, Maven Central, Nokia, OpenBao, OSTIF, Perl, PHP, purl/AboutCode, Rust, Scala, ecosyste.ms, and the Sovereign Tech Agency. The group started a ten-person working group on a common vocabulary for project criticality and planned follow-up meetings on how ecosystems handle abandoned packages. Roundtables are key to building and maintaining a community around our work; we've found the cross-pollination that happens when getting the right people in a room is invaluable.  
* **SCORED**: We provided a \$10,000 grant to support the SCORED paper track at OpenSSF Community Day in Prague.

### **Media Roundup**

We continue to publish blogs multiple times a week (usually written by our grant recipients), available at [alpha-omega.dev/resources/blog/](https://alpha-omega.dev/resources/blog/), and case studies, available at [alpha-omega.dev/case-studies/](https://alpha-omega.dev/case-studies/).

#### **Case studies and program news**

* [Case Study: How PHP's Security Engineer in Residence Helped Coordinate the PHP2Shell Response](https://alpha-omega.dev/blog/case-study-how-phps-security-engineer-in-residence-helped-coordinate-the-php2shell-response/)  
* [Securing Hex: How Alpha-Omega Helped Strengthen a Package Ecosystem with 15 Billion Downloads](https://alpha-omega.dev/blog/securing-hex-how-alpha-omega-helped-strengthen-a-package-ecosystem-with-15-billion-downloads/)  
* [That Was Quite the Week](https://alpha-omega.dev/blog/that-was-quite-the-week/)  
* [Securing Open Source Together: Highlights from Our Alpha-Omega Roundtable at OSS EU 2026](https://alpha-omega.dev/blog/securing-open-source-together-highlights-from-our-alpha-omega-roundtable-at-oss-eu-2026/)  
* [What makes a good Alpha-Omega grant proposal?](https://alpha-omega.dev/blog/what-makes-a-good-alpha-omega-grant-proposal/)

#### **From our grant recipients**

* [256 Advisories in Five Months: Results from the Drupal AI Security Initiative](https://alpha-omega.dev/blog/256-advisories-in-five-months-results-from-the-drupal-ai-security-initiative/)  
* [In the Open: Security in the age of AI](https://www.drupal.org/association/blog/in-the-open-security-in-the-age-of-ai) (Drupal Association)  
* [Node.js now issues its CVEs through the OpenJS Foundation CNA](https://openjsf.org/blog/nodejs-issues-its-cves-through-openjs-foundation)  
* [So You Got Your First GHSA. Don't Panic.](https://alpha-omega.dev/blog/so-you-got-your-first-ghsa-dont-panic/)  
* [Reducing slop LLM reports by documenting your project's intended use case](https://alpha-omega.dev/blog/reducing-slop-llm-reports-by-documenting-your-projects-intended-use-case/)  
* [De-fanging dangerous triggers in GitHub Actions across an organization](https://alpha-omega.dev/blog/de-fanging-dangerous-triggers-in-github-actions-across-an-organization/)  
* [Fewer keys under the doormat: why trusted publishing matters for Open VSX](https://alpha-omega.dev/blog/fewer-keys-under-the-doormat-why-trusted-publishing-matters-for-open-vsx/)  
* [Trusted Publishing for SBOMs](https://alpha-omega.dev/blog/trusted-publishing-for-sboms/) (Eclipse Foundation)  
* [Artifact integrity for Packagist and Composer](https://alpha-omega.dev/blog/artifact-integrity-for-packagist-and-composer/)  
* [Meet Arlo Siemsen: Distribution Engineer for the Rust Supply Chain](https://alpha-omega.dev/blog/meet-arlo-siemsen-distribution-engineer-for-the-rust-supply-chain/)  
* [Needles, Haystacks, and Numbers Between 0 and 1](https://rustfoundation.org/media/needles-haystacks-and-numbers-between-0-and-1/) (Rust Foundation)  
* [A safety net for eBPF: adding KASAN support to JITed programs](https://alpha-omega.dev/blog/a-safety-net-for-ebpf-adding-kasan-support-to-jited-programs/)  
* [This Week in Perl Fundraising](https://alpha-omega.dev/blog/this-week-in-perl-fundraising/)

#### **Audits**

* [LangChain Audit Complete\!](https://alpha-omega.dev/blog/langchain-audit-complete/)  
* [io\_uring Audit Complete\!](https://alpha-omega.dev/blog/io_uring-audit-complete/)  
* [Mbed-TLS Audit Complete\!](https://alpha-omega.dev/blog/mbed-tls-audit-complete/)  
* [vLLM audit complete\!](https://alpha-omega.dev/blog/vllm-audit-complete/)

#### **Press, podcasts, and talks**

* [Why AI could threaten much of the world's digital infrastructure](https://www.aljazeera.com/news/2026/10/30/why-ai-could-threaten-much-of-the-worlds-digital-infrastructure) (Al Jazeera)  
* [The Apache Software Foundation with Ruth Suehle](https://opensourcesecurity.io/2026/2026-11-ruth-asf/) (Open Source Security podcast)  
* [The ASF Responsible AI Initiative (with Jeff Genender & Andrew Musselman)](https://www.youtube.com/watch?v=DgQtZzeHX2w) (video)  
* [Python Security: What we've done, now AI & Glasswing are changing everything](https://www.youtube.com/watch?v=RP5djmTSbCk) (PyCon US talk, sponsored by Alpha-Omega)

Andrew Nesbitt continues to [blog regularly](https://nesbitt.io/posts/) on topics we care deeply about, including [Weekend at Bernie's II](https://alpha-omega.dev/blog/weekend-at-bernies-ii/), [Signing and Attestations Across Package Registries](https://nesbitt.io/2026/10/30/signing-and-attestations-across-package-registries.html), [Unfinished Work in Package Security](https://nesbitt.io/2026/09/22/unfinished-work-in-package-security.html), and [Package Manager Trends](https://nesbitt.io/2026/09/10/package-manager-trends.html).

### **Up Next**

* **SEiR**: We'll be seeking additional funders over the next two months. CPAN's April Task Force will publish its final report as its term closes.  
* **Grants**: Our next grant season starts in January 2027, with four categories: audits, staffing, package registry security, and experiments. Kevin King wrote up [what makes a good proposal](https://alpha-omega.dev/blog/what-makes-a-good-alpha-omega-grant-proposal/). We expect package registry proposals to show progress against the OpenSSF guidelines at repos.openssf.org. If you're interested in applying, find us in \#alpha-omega on the OpenSSF Slack or at our monthly public meeting.  
* **Annual Report**: We're working on our 2026 Annual Report, which we expect to publish in January.  
* **Roundtable follow-ups**: The criticality working group and the abandoned package discussions from Prague will continue.  
* **Meetings and events**: We continue to hold regular meetings with our key stakeholders, including SEiRs. We continue to speak (and support our grant recipients speaking) at major conferences around the world.

### **Funding Updates**

* Google renewed its membership with a \$2.5 million contribution.  
* We welcomed Citi as the first dedicated funder for the SEiR program.  
* Recent grants include Packagist (Artifact Integrity for Packagist.org and Composer), Rust (TUF-based signing, mirroring, and verification in Cargo and rustup), the Rust Foundation (Discovery and prototyping for an ecosystem curation program) and the SCORED paper track. The full list is on our [grant recipients](https://alpha-omega.dev/grants/grantrecipients/) page.

### **Questions/Issues for the TAC**

None at this time.

