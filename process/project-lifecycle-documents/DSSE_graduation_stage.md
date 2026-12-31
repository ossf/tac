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
| Joshua Lock | @joshuagl | King's College London |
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

DSSE was also [implemented in TypeScript and adopted](https://github.com/openclaw/openclaw/pull/98299) by the most starred project on GitHub, (https://github.com/openclaw/openclaw/pull/98299) [OpenClaw](https://github.com/openclaw/openclaw).   

Sigstore, SLSA, gittuf, in-toto, TUF, and many other OpenSSF / CNCF projects use DSSE.

### Release cadence
The different implementations of DSSE do have regular releases.  However, DSSE was designed to be simple and not need to change.  The 1.0.0 release was 5 years ago and it has had two patch updates since.  So the specification itself is stable.  DSSE recently joined the [Software Supply Chain Security Series](https://github.com/software-supply-chain-security-series) and is proceeding with ISO standardization.

The latest specification version is [1.0.2](https://github.com/dsse-lf/dsse/tree/v1.0.2). 

### Governance
[Project governance is documented](https://github.com/dsse-lf/dsse/blob/master/governance/01-community-specification-license-v1.md) following the Community Specification License 1.0 model from the Joint Development Foundation (JDF).

- [Governance Repository](https://github.com/dsse-lf/dsse/tree/master/governance)
- [MAINTAINERS.md](https://github.com/dsse-lf/dsse/blob/master/MAINTAINERS.md)

The Steering Committee can be reached at:
- GitHub: @dsse-lf/dsse
- Slack: https://cloud-native.slack.com (#dsse)

**Roadmap and Goals:**

The project roadmap is here: https://github.com/dsse-lf/dsse#roadmap

Our major 2027 goal is ISO standardization of v1.0.2.

**Meeting Cadence:**

The project holds meetings with the monthly TUF and in-toto community meetings.  Given the very infrequent need for DSSE related discussions, those meetings serve as touch points for DSSE, when needed.

**Software Development Practices:**

As a specification project, DSSE follows mature development practices:
- Semantic versioning for specification releases
- Community Specification Development Process for changes
- Clear version management policies documented in governance

**SLSA Build System Hardening:**

N/A - DSSE is a specification and does not need build hardening.

### Security audit

N/A - DSSE is a specification project. Traditional security audits apply to software implementations, not specifications. The specification itself undergoes extensive community review and consensus processes through the Community Specification model.  However, our implementations have been subject to frequent security audits, especially as parts of the audits for dependent components, especially TUF and in-toto.

### Project References

 Reference              | URL |
|-----------------------|-----|
| Repo                  | https://github.com/dsse-lf/dsse#dsse-dead-simple-signing-envelope    |
| Website               |  https://github.com/dsse-lf/dsse#dsse-dead-simple-signing-envelope   |
| Security.md | N/A (specification project) |
| Roadmap               |  https://github.com/dsse-lf/dsse#roadmap   |
| Governance | https://github.com/dsse-lf/dsse/tree/master/governance |
| Specification | https://github.com/dsse-lf/dsse/tree/v1.0.2 |
| Slack | https://cloud-native.slack.com (#dsse)  We plan to move to the OpenSSF slack after admission |
