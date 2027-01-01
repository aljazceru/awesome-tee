# awesome-tee
A curated list of resources about Trusted Execution Environments (Intel SGX, Intel TDX, AMD SEV-SNP, AWS Nitro Enclaves, Arm CCA, and NVIDIA Confidential Computing).

## Intel SGX
### Tutorials & Samples
- [Linux Installation Instructions & Guides](https://download.01.org/intel-sgx/latest/linux-latest/docs)
   - [Solving Ubuntu apt-get NO_PUBKEY problem](https://github.com/akalmykov/awesome-tee/blob/main/intel-sgx-apt-repo-ubuntu.md)
- [SGX101](https://sgx101.gitbook.io/sgx101/)
- [Intel SGX SDK](https://github.com/intel/confidential-computing.sgx) - Official Intel® Software Guard Extensions SDK, PSW, and Linux runtime.
- [Confidential Computing Zoo](https://github.com/intel/confidential-computing-zoo) - Reference confidential computing solutions and tutorials across Intel SGX and Intel TDX.

### Utils
- [SGX-hadware test](https://github.com/ayeks/SGX-hardware)

### SGX Libraries
- [Intel® Software Guard Extensions SSL](https://github.com/intel/intel-sgx-ssl)

### SDKs and LibOS based on SGX
- [Fortanix](https://www.fortanix.com/intel-sgx)
   - [Rust EDP](https://edp.fortanix.com/docs/)
- [Teaclave](https://teaclave.apache.org/)
- [Gramine](https://gramineproject.io/)
- [Scone](https://scontain.com/index.html?lang=en)
- [MesaTEE](https://anquan.baidu.com/product/mesatee)
- [MesaPy](https://github.com/mesalock-linux/mesapy)
- [Edgeless Systems EGo](https://www.edgeless.systems/products/ego/)
- [Edgeless RT](https://github.com/edgelesssys/edgelessrt)
- [Enarx](https://enarx.dev/)
- [Occlum](https://github.com/occlum/occlum)
- [Mystikos](https://github.com/deislabs/mystikos)
- [SGX-LKL-OE (Open Enclave Edition)](https://github.com/lsds/sgx-lkl)

### SGX and Rust
- [Secure computation in Rust: Using Intel's SGX instructions with Teaclave and Fortanix](https://blog.lambdaclass.com/secure-computation-in-rust-using-intels-sgx-instructions-with-teaclave-and-fortanix)

### SGX Cloud providers
- [Alpha3Cloud](https://alpha3cloud.com/public-cloud/compute/intel-sgx/)
   - [SGX hardware test results](https://github.com/akalmykov/awesome-tee/blob/main/sgx-hardware-Alpha3Cloud.md)
- [OVHCloud](https://www.ovhcloud.com/en/bare-metal/uc-confidential-computing/)
- [Alibaba Cloud](https://www.alibabacloud.com/help/en/ecs/user-guide/build-an-sgx-encrypted-computing-environment)
- [IBM](https://cloud.ibm.com/docs/bare-metal?topic=bare-metal-bm-server-provision-sgx)
- [Vultr](https://zenlot.medium.com/intel-sgx-development-on-vultr-30cdfd5c9754)

### SGX and Web
- [SGX-ready NGINX open source server](https://github.com/enclaive/enclaive-docker-nginx-sgx)

### SGX and Blockchains
- [Demystifying remote attestation by taking it on-chain](https://collective.flashbots.net/t/demystifying-remote-attestation-by-taking-it-on-chain/2629)
- [DCAP v3 on-chain remote attestation](https://github.com/automata-network/automata-dcap-v3-attestation)
- [EPID on-chain remote attestation](https://github.com/PufferFinance/rave/) (EPID is deprecated)

## Intel TDX
### SDKs, Guest Libraries & Tooling
- [dstack](https://github.com/Dstack-TEE/dstack) - Developer-friendly SDK and runtime for deploying containerized applications into Intel TDX confidential VMs.
- [go-tdx-guest](https://github.com/google/go-tdx-guest) - Go library wrapping `/dev/tdx-guest` for quote generation and verification on Linux.
- [Canonical TDX](https://github.com/canonical/tdx) - Ubuntu host, guest, and attestation tooling for Intel TDX deployments.
- [Intel Trust Authority Go Client](https://github.com/intel/trustauthority-client-for-go) - Official Go client and attestation adapters for Intel Trust Authority.
- [tdx-workload-attestation](https://github.com/IntelLabs/tdx-workload-attestation) - Intel Labs library for attesting VM workloads inside Intel TDX environments.
- [go-tdx-qpl](https://github.com/edgelesssys/go-tdx-qpl) - Go implementation of Intel TDX Quote Provider Library for quote generation and verification.
- [tinfoilsh/cvmimage](https://github.com/tinfoilsh/cvmimage) - Confidential VM image builder with measured boot for Intel TDX and AMD SEV-SNP.
- [chutes-guest-boot](https://github.com/chutesai/chutes-guest-boot) - Measured boot chain (OVMF firmware and kernel) for Intel TDX and AMD SEV-SNP confidential guests.
- [chutes-vm-endpoint-gate](https://github.com/chutesai/chutes-vm-endpoint-gate) - Attestation route and end-to-end encryption gate for customer-built Intel TDX VMs.

### TDX Cloud providers
- [Phala Cloud](https://cloud.phala.network/)

## AMD SEV-SNP
- [snpguest](https://github.com/virtee/snpguest) - CLI tool for requesting and verifying AMD SEV-SNP attestation reports from inside a guest VM.
- [snphost](https://github.com/virtee/snphost) - Administrative utility for managing and validating AMD SEV-SNP host firmware and certificates.
- [sev-snp-measure](https://github.com/virtee/sev-snp-measure) - Reference tool to precompute AMD SEV, SEV-ES, and SEV-SNP launch measurements.
- [go-sev-guest](https://github.com/google/go-sev-guest) - Go library wrapping `/dev/sev-guest` for AMD SEV-SNP attestation report generation and verification.
- [gce-tcb-verifier](https://github.com/google/gce-tcb-verifier) - Reference library for creating and verifying signed GCE confidential VM firmware reference values.
- [COCONUT-SVSM](https://github.com/coconut-svsm/svsm) - Secure VM Service Module providing vTPM and privileged services inside AMD SEV-SNP guests.

## AWS Nitro Enclaves
- [aws-nitro-enclaves-cli](https://github.com/aws/aws-nitro-enclaves-cli) - Official CLI for building EIF images and managing AWS Nitro Enclaves.
- [aws-nitro-enclaves-nsm-api](https://github.com/aws/aws-nitro-enclaves-nsm-api) - Rust library for interacting with the Nitro Secure Module (NSM) for attestation and entropy.
- [aws-nitro-enclaves-sdk-c](https://github.com/aws/aws-nitro-enclaves-sdk-c) - Official C SDK for AWS Nitro Enclaves with AWS KMS integration.
- [sample-nitro-enclaves-attestation](https://github.com/aws-samples/sample-nitro-enclaves-attestation) - Reference sample demonstrating end-to-end AWS Nitro Enclave attestation verification.
- [pontifex](https://github.com/worldcoin/pontifex) - Rust library for building and communicating with AWS Nitro Enclaves.
- [nitrum](https://github.com/matzapata/nitrum) - Rust toolkit and CLI for building and deploying applications inside AWS Nitro Enclaves.
- [nsm-nitro-enclave-utils](https://github.com/tannaurus/nsm-nitro-enclave-utils) - Utilities simplifying NSM attestation document handling and local development for Nitro Enclaves.
- [Humane-RAFW-NE](https://github.com/acompany-develop/Humane-RAFW-NE) - Remote attestation framework for AWS Nitro Enclaves.
- [nitro-exchange-rs](https://github.com/cmmarslender/nitro-exchange-rs) - Cryptographically attested key exchange and encryption service for AWS Nitro Enclaves.
- [aws-nitro-enclave-attestation](https://github.com/automata-network/aws-nitro-enclave-attestation) - CLI and library for verifying AWS Nitro Enclave attestation documents.
- [nitro-validator](https://github.com/base/nitro-validator) - Solidity verifier for AWS Nitro Enclave attestation documents on-chain.

## Arm CCA
- [TF-RMM](https://github.com/TF-RMM/tf-rmm) - Trusted Firmware reference implementation of the Arm Confidential Compute Architecture Realm Management Monitor (RMM).
- [cca-rmm-acs](https://github.com/ARM-software/cca-rmm-acs) - Architecture Compliance Suite tests for verifying Arm CCA RMM implementations.
- [Veraison Services](https://github.com/veraison/services) - Open-source attestation verification services supporting Arm CCA, PSA, and multi-platform RATS workflows.
- [veraison/ccatoken](https://github.com/veraison/ccatoken) - Go library for parsing and verifying Arm CCA attestation tokens.
- [veraison/rust-ccatoken](https://github.com/veraison/rust-ccatoken) - Rust implementation of Arm CCA attestation token parsing and verification.
- [veraison/cca-realm-measurements](https://github.com/veraison/cca-realm-measurements) - Tool for computing Arm CCA Realm Initial Measurements (RIM) and Realm Extensible Measurements (REM).
- [veraison/evcli](https://github.com/veraison/evcli) - CLI for inspecting and verifying attestation evidence with Veraison.

## GPU Confidential Computing & Confidential AI
### NVIDIA Confidential Computing & GPU Attestation
- [NVIDIA nvtrust](https://github.com/NVIDIA/nvtrust) - Official NVIDIA open-source tools and local/remote GPU verifiers for H100/H200/B200 Confidential Computing.
- [NVIDIA Attestation SDK](https://github.com/NVIDIA/attestation-sdk) - C++ SDK for collecting and verifying NVIDIA GPU and NVSwitch confidential computing evidence.
- [az-cgpu-onboarding](https://github.com/Azure/az-cgpu-onboarding) - Scripts and tooling for onboarding and attesting NVIDIA Confidential GPU VMs on Azure.
- [confidential-gpu-attestation-evidence](https://github.com/VoltageGPU/confidential-gpu-attestation-evidence) - Re-verifiable Intel TDX and NVIDIA GPU attestation evidence bundles captured from tenant VMs.
- [Confidential-GPU-LLM-Serving-Performance-Profiling](https://github.com/bearhw/Confidential-GPU-LLM-Serving-Performance-Profiling) - Benchmarks and profiling tools for LLM serving under NVIDIA GPU Confidential Computing.

### Confidential Inference Frameworks, SDKs & Verifiers
- [Confidential Inference Directory](https://confidentialinference.net) - Live directory comparing TEE-based AI inference providers by models, pricing, and attestation evidence.
- [private-ai-gateway](https://github.com/Dstack-TEE/private-ai-gateway) - Attested gateway for confidential AI inference built on dstack and Intel TDX.
- [NEAR AI Inference SDK](https://github.com/nearai/inference-sdk) - Client SDK for verifying TEE attestations and encrypting inference requests (including X-Wing post-quantum encryption).
- [NEAR AI Cloud Verifier](https://github.com/nearai/nearai-cloud-verifier) - Standalone verifier for CPU and NVIDIA GPU attestation quotes from confidential inference endpoints.
- [tinfoil-cli](https://github.com/tinfoilsh/tinfoil-cli) - CLI for verifying enclave attestations and running a local verified proxy to confidential models.
- [tinfoil-python](https://github.com/tinfoilsh/tinfoil-python) - OpenAI-compatible Python client with built-in enclave attestation verification.
- [tinfoil-go](https://github.com/tinfoilsh/tinfoil-go) - OpenAI-compatible Go client with built-in enclave attestation verification.
- [tinfoil-js](https://github.com/tinfoilsh/tinfoil-js) - OpenAI-compatible JavaScript/TypeScript client with built-in enclave attestation verification.
- [confidential-model-router](https://github.com/tinfoilsh/confidential-model-router) - Orchestration router for confidential AI inference enclaves.
- [confidential-agent-sandbox](https://github.com/tinfoilsh/confidential-agent-sandbox) - Isolated enclave sandboxes for running AI agents with hardware-backed memory protection.
- [Maple](https://github.com/MaplePrivacyLabs/Maple) - Open-source private AI chat client backed by attested TEE inference.
- [x0ne-Engine](https://github.com/x0ne-labs/x0ne-Engine) - Open-source confidential inference engine running open-weight models inside attested hardware VMs.
- [ballast](https://github.com/Mindpool-Labs/ballast) - Hardware-agnostic Rust confidential inference control plane for vLLM, SGLang, MLX, and llama.cpp.
- [confidential-ml-transport](https://github.com/cyntrisec/confidential-ml-transport) - Attestation-bound encrypted tensor transport for confidential ML inference over VSock and TCP.
- [Red Hat Confidential AI Inference Quickstart](https://github.com/rh-ai-quickstart/confidential-ai-inference) - Reference deployment for serving LLMs inside Confidential Containers with remote attestation.
- [Azure Confidential AI Workshop](https://github.com/microsoft/confidential-ai-workshop) - Hands-on tutorials for running confidential AI workloads on Azure Confidential Computing.

## Multi-TEE Orchestration & Attestation Libraries
- [Confidential Containers (CoCo)](https://github.com/confidential-containers/confidential-containers) - CNCF sandbox project enabling cloud-native confidential computing across TDX, SEV-SNP, and s390x.
- [CoCo Trustee](https://github.com/confidential-containers/trustee) - Key Broker Service (KBS) and Attestation Service for verifying TEE evidence and releasing secrets.
- [CoCo Guest Components](https://github.com/confidential-containers/guest-components) - In-guest attestation agent and secret-handling components for Confidential Containers.
- [Edgeless Contrast](https://github.com/edgelesssys/contrast) - Confidential Kubernetes platform for deploying attested workloads across AMD SEV-SNP and Intel TDX.
- [attestation-rs](https://github.com/confidential-dot-ai/attestation-rs) - Multi-platform Rust library for TEE attestation generation and verification.
- [attestation-go](https://github.com/confidential-dot-ai/attestation-go) - Multi-platform Go library for TEE attestation generation and verification.

## Verifiable Proxies, RA-TLS & Attested Transport
- [flashbots/attested-tls](https://github.com/flashbots/attested-tls) - Primitives for building Remote Attested TLS (RA-TLS) channels bound to TEE quotes.
- [flashbots/attested-tls-proxy](https://github.com/flashbots/attested-tls-proxy) - HTTP attested TLS proxy server and client for communicating with confidential VM services.
- [flashbots/flashtestations](https://github.com/flashbots/flashtestations) - On-chain and off-chain attestation tooling for verifiable TEE workloads.
- [Barkhausen-Institut/ratls](https://github.com/Barkhausen-Institut/ratls) - Remote Attestation integrated with Transport Layer Security (RA-TLS) implementation.
- [openhttpa-rs](https://github.com/OpenHTTPA/openhttpa-rs) - Rust implementation of OpenHTTPA for high-assurance attested confidential HTTP transport.
- [attest-proxy](https://github.com/AdverserialAI/attest-proxy) - Attested confidential-inference proxy with HPKE encryption, signed receipts, and quote verification.
- [ppq-enclave-proxy](https://github.com/PayPerQ/ppq-enclave-proxy) - Confidential API proxy running chat completions inside an AWS Nitro Enclave.
- [venice-e2ee-proxy](https://github.com/AxLabs/venice-e2ee-proxy) - OpenAI-compatible proxy adding client-side end-to-end encryption for TEE-backed inference models.
- [privatemode-proxy](https://github.com/Open-Paws/privatemode-proxy) - OpenAI-compatible proxy for end-to-end encrypted confidential AI deployments.

## Reproducible TEE & CVM Image Builders
- [flashbots-images](https://github.com/flashbots/flashbots-images) - Reproducible, hardened Linux confidential VM images built with mkosi for verifiable measured boot.
- [lanzaboote](https://github.com/nix-community/lanzaboote) - Secure Boot and measured boot tooling for reproducible NixOS images.

## Specifications & 2026 Research Papers
### Standards & Specifications
- [RFC 9334: Remote ATtestation procedureS (RATS) Architecture](https://datatracker.ietf.org/doc/rfc9334/) - IETF standard architecture for remote attestation roles, evidence, and appraisal flows.
- [IETF RATS EAT Measured Component / Attestation Profile (draft-ietf-rats-eat-da)](https://datatracker.ietf.org/doc/html/draft-ietf-rats-eat-da-01) - IETF RATS draft defining Entity Attestation Token profiles for delegated attestation.
- [Arm CCA Reference Attestation Token (draft-ffm-rats-cca-token)](https://www.ietf.org/ietf-ftp/internet-drafts/draft-ffm-rats-cca-token-05.html) - IETF Internet-Draft specifying the Arm CCA CBOR/COSE attestation token format.

### 2026 Papers
- [O-MoE: Oblivious Mixture-of-Experts in Confidential LLM Inference (arXiv:2612.25731)](https://arxiv.org/abs/2612.25731) - Mitigating expert-routing side channels in confidential MoE LLM serving.
- [BOLT-KV: Rethinking KV Movement in Confidential LLM Serving (arXiv:2612.22447)](https://arxiv.org/abs/2612.22447) - Optimizing encrypted KV-cache movement across CPU and GPU TEE boundaries.
- [Attestable Audit: Property-Based Attestation for Proprietary Workloads without Artifact Disclosure (arXiv:2610.04480)](https://arxiv.org/abs/2610.04480) - Property-based remote attestation verifying workload properties without revealing source artifacts.
- [Benchmarking Confidential Computing Performance on NVIDIA Blackwell GPUs (arXiv:2608.26575)](https://arxiv.org/abs/2608.26575) - Empirical performance analysis of confidential computing on NVIDIA Blackwell GPUs.
- [AMD SEV-SNP: A Confidential Computing Primer (arXiv:2608.04039)](https://arxiv.org/abs/2608.04039) - Comprehensive technical primer on AMD SEV-SNP architecture, memory encryption, and attestation.
- [Hardware-Rooted Attestation for AI-Agent Evidence (arXiv:2608.00801)](https://arxiv.org/abs/2608.00801) - Composing IETF RATS hardware attestation with verifiable AI-agent action evidence packages.
- [Benchmarking Confidential GPU Inference on NVIDIA H100 under Intel TDX (arXiv:2607.19353)](https://arxiv.org/abs/2607.19353) - End-to-end latency and throughput measurements for H100 + Intel TDX confidential LLM inference.
- [The Serialized Bridge: Understanding and Recovering LLM Serving Performance under Blackwell GPU Confidential Computing (arXiv:2606.23969)](https://arxiv.org/abs/2606.23969) - Analyzing PCIe/host-device bottlenecks in Blackwell confidential LLM serving.
- [Two-Way Confidential VMs (2cVM): Collaborative Confidential Computing for Mutually Distrustful Parties (arXiv:2606.10615)](https://arxiv.org/abs/2606.10615) - Extending CVM trust models to multi-party confidential execution.
- [EBCC: Enclave-Backed Confidential Containers via OCI-Compatible Runtime Integration (arXiv:2605.13676)](https://arxiv.org/abs/2605.13676) - Integrating enclave-backed isolation directly into OCI-compatible container runtimes.
