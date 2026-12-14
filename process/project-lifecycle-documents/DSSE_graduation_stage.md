## Project graduation application

It is the shared view of the DSSE maintainers that DSSE meets the requirements of a **Graduated** project within the OpenSSF.

Below are the details of the project's readiness for graduation.

### Project has met all Incubating requirements

See below for details that show thresholds and activities that surpass the incubating and sandbox requirements.

### List of project maintainers
DSSE has maintainers across many different companies (Google, NYU, Purdue, Apple, Bloomberg, Edera, Verizon, and the Eclipse Foundation).

| Name | GitHub Username | Affiliation |
|------|-----------------|-------------|
| Justin Cappos | @JustinCappos | New York University |
| Santiago Torres-Arias | @SantiagoTorres | Purdue University |
| Mark Lodato | @MarkLodato | Google |
| Tom Hennen | @TomHennen | Google |
| Trishank Karthik Kuppusamy | @trishankatdatadog | Apple |
| Aditya Sirish A Yelgundhalli | @adityasaky | Bloomberg |
| Marina Moore | @mnm678 | Edera |
| Joshua Lock | @joshuagl | Verizon |
| Lukas Pühringer | @lukpueh | Eclipse Foundation |

### Mission of the project
Simple, foolproof standard for signing arbitrary data.  Signature wrappers are full of footguns. DSSE makes a way to sign data that is so simple that someone has to try very, very hard to mess it up.

### Project adoption

DSSE is a dependency of many popular projects.

There are [more than 8K projects](https://github.com/secure-systems-lab/go-securesystemslib/network/dependents) using [the Go implementation](https://github.com/secure-systems-lab/go-securesystemslib/network/dependents) as a dependency.  Here is a list of those which have more than 10K stars at the time of writing.
| name | stars | repo_name |
|------|------:|-----------|
| moby/moby | 72379 | moby |
| traefik/traefik | 66079 | traefik |
| wagoodman/dive | 54804 | dive |
| mudler/LocalAI | 50798 | LocalAI |
| cli/cli | 47642 | cli |
| aquasecurity/trivy | 40133 | trivy |
| The-Vibe-Company/quivr | 39687 | quivr |
| docker/compose | 39250 | compose |
| portainer/portainer | 38979 | portainer |
| 1Panel-dev/1Panel | 37626 | 1Panel |
| derailed/k9s | 35290 | k9s |
| podman-container-tools/podman | 33492 | podman |
| rancher/rancher | 26432 | rancher |
| gitlabhq/gitlabhq | 24580 | gitlabhq |
| gravitational/teleport | 21183 | teleport |
| keploy/keploy | 20185 | keploy |
| elizaOS/eliza | 19972 | eliza |
| coder/coder | 17619 | coder |
| kubernetes/kops | 16727 | kops |
| dagger/dagger | 16690 | dagger |
| goreleaser/goreleaser | 16206 | goreleaser |
| GoogleContainerTools/skaffold | 15927 | skaffold |
| hashicorp/packer | 15848 | packer |
| loft-sh/devpod | 15366 | devpod |
| coredns/coredns | 14501 | coredns |
| OpenNHP/opennhp | 13971 | opennhp |
| gitpod-io/gitpod | 13803 | gitpod |
| anchore/grype | 13443 | grype |
| meshery/meshery | 12468 | meshery |
| future-architect/vuls | 12390 | vuls |
| crossplane/crossplane | 12311 | crossplane |
| earthly/earthly | 12054 | earthly |
| kubescape/kubescape | 12047 | kubescape |
| siderolabs/talos | 11666 | talos |
| podman-container-tools/skopeo | 11469 | skopeo |
| google/go-github | 11358 | go-github |
| imgproxy/imgproxy | 11245 | imgproxy |
| hashicorp/terraform-provider-aws | 11176 | terraform-provider-aws |
| getlago/lago | 10987 | lago |
| getarcaneapp/arcane | 10973 | arcane |
| moby/buildkit | 10477 | buildkit |
| tilt-dev/tilt | 10168 | tilt |
| anchore/syft | 10043 | syft |

[The Python implementation](https://github.com/secure-systems-lab/securesystemslib/) also has [more than a thousand dependents](https://github.com/secure-systems-lab/securesystemslib/network/dependents).  

DSSE was also [adopted by] the most starred project on GitHub, (https://github.com/openclaw/openclaw/pull/98299) [OpenClaw](https://github.com/openclaw/openclaw).  OpenClaw reimplemented DSSE in TypeScript.  

Sigstore, SLSA, gittuf, in-toto, TUF, and many other OpenSSF / CNCF projects use DSSE.

### Release cadence
The different implementations of DSSE do have regular releases of the library.  However, DSSE was designed to be simple and not need to change.  So the specification itself is stable.  DSSE recently joined the [Software Supply Chain Security Series](https://github.com/software-supply-chain-security-series) and is proceeding with ISO standardization.

### Governance
Projects must have documented project governance and be able to demonstrate that governance in action.
  * "link to governance documents"

Have a defined and documented roadmap and annual goals for the project
  * "link to roadmap and goals"

Project has met at least 4 times over a period of at least 2 months since becoming incubating
  * "link to meeting agenda"

Implements, practices, and refines mature software development and release practices, such as adherence to semantic versioning, and having a declared policy for stable releases and backported fixes.
  * "link to policy for (or describe here) software development and release practices"

Projects should harden their build systems in accordance with the SLSA Framework
  * "link to policy for (or describe here) hardened build system"

### Security audit
When applicable, projects must have completed a security audit through a third party and addressed audit findings and recommendations.
  * "link to results of security audit"

### Security Baseline

The project meets all applicable Security Baseline requirements:
 * [ ] [Security Baseline - Once Sandbox](https://github.com/ossf/tac/blob/main/process/security_baseline.md#security-baseline---once-sandbox)
 * [ ] [Security Baseline - To Become Incubating](https://github.com/ossf/tac/blob/main/process/security_baseline.md#security-baseline---to-become-incubating)
 * [ ] [Security Baseline - Once incubating](https://github.com/ossf/tac/blob/main/process/security_baseline.md#security-baseline---once-incubating)
 * [ ] [Security Baseline - To Become Graduated](https://github.com/ossf/tac/blob/main/process/security_baseline.md#security-baseline---to-become-graduated)

### Project References
The project must provide a list of existing resources with links to the repository, website, a roadmap, contributing guide, demos and walkthroughs, and any other material to showcase the existing breadth, maturity, and direction of the project.

 Reference              | URL |
|-----------------------|-----|
| Repo                  | https://github.com/dsse-lf/dsse#dsse-dead-simple-signing-envelope    |
| Website               |  https://github.com/dsse-lf/dsse#dsse-dead-simple-signing-envelope   |
| Contributing guide (Go implementation)    | https://github.com/secure-systems-lab/go-securesystemslib#contributing    |
| Security.md           |     |
| Roadmap               |     |
| Demos                 |     |
| Best Practices Badge  |     |
| Scorecard integration |     |
| Other                 |     |
