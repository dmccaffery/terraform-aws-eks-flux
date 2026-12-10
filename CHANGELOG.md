# Changelog

## [1.0.0](https://github.com/dmccaffery/terraform-aws-eks-flux/compare/v0.2.1...v1.0.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* **application:** modules/application reconciles its seed on every apply. An application image must stop shipping flux/ copies of the <name>-manifests ResourceSetInputProvider and ResourceSet before the module is bumped, or the image's Kustomization and terraform fight over them. image.channel = "stable" with image.semver is now rejected.
* staging is no longer a channel; promotion_environment, staging_retention_count, signed_identity_subjects.manifests_edge and manifest_publishers[*].subjects are removed, and publishers are no longer trusted from release tags or the promotion environment. See docs/reference/migrating.md.
* **artifact-store:** new manifest repositories reject moving the edge, staging and stable tags; publishers must push immutable channel builds instead.
* **flux:** a cluster on the edge, staging or stable channel now follows the newest immutable build (edge: <base>-edge.<ts>.g<commit>, staging: X.Y.Z-staging.<ts>.g<commit>, stable: vX.Y.Z) instead of a moving channel tag, so the platform manifests must publish builds in that shape before clusters take this version, and their flux component must apply the same ref patch.
* **application:** image.tag (an exact, moving channel tag) is replaced by image.channel = "edge" | "staging" | "stable", which follows the channel's immutable builds. image.semver and image.channel are mutually exclusive; with neither the seed follows >=0.0.0 as before.
* **application:** modules/application no longer accepts node_groups. Call modules/node-group beside the application, fed from the cluster's application_target.
* network.restrict_default_security_group now requires network.endpoint_security_group_ids. The four per-port self egress rules are replaced by one all-traffic self rule.
* applications[*].dex_clients is removed. Applications ship DexClient objects in their own images, reconciled by the platform's dex-client-controller (flux-manifests must run it first). Applying deletes each application client's dex-client-<id> secret and its DEX_CLIENTS row; platform clients (flux-web, kubectl) are unchanged. See "Migrating from 4.x".
* var.patchy, var.stack_components, workload_identity.patchy_egress_broker and the patchy-status entry of sso.clients are removed; modules/secrets is renamed modules/sso-secrets and drops stack_components, agent_harnesses, claude_provider and every patchy container; flux.sync.url now defaults to oci://<registry>/manifests/platform and requires platform-manifests (flux-manifests) >= 4.0.0. The ordered cut-over of a running cluster is documented under "Migrating from 3.x" in both READMEs.
* **artifact-store:** github.manifests_id is replaced by github.manifest_publishers; the platform publisher role is renamed from <name>-manifest-publisher to <name>-<repo>-publisher (moved blocks keep it tracked, the name change replaces it) - update the platform repo's AWS_MANIFEST_PUBLISHER_ROLE from the manifest_publishers output.
* system_node_pool is renamed to system_node_group with no moved blocks, so node groups are recreated on the next apply; the cluster IAM role rename changes role_arn, which forces replacement of the EKS cluster itself.
* dns.public_zone is removed (the public zone is always required when dns.zone_name is set), the dns output no longer carries zone_id (use zone_ids.public / zone_ids.private), and the DNS_ZONE_ID cluster var is no longer published (flux-manifests now consumes the per-flavour ids).
* **iam:** the secret-sync contract changed sides together -- requires a flux-manifests release with the IRSA sync dialect (sync KSA eks.amazonaws.com/role-arn annotations composed from SECRETS_ROLE_PREFIX, usePodIdentity "false", sts.amazonaws.com token audience).
* requires flux-manifests >= 3.0.0, whose artifact ships the aws/google/common trees; the old single ./stack entrypoint no longer exists there. Clusters applying this version sync sync.path "aws" -- pin flux.sync.path explicitly only to override the tree.
* **sso:** sso.connectors (map) is replaced by sso.connector (a single object; id optional, defaulting to type) in the root module, examples/complete, and modules/secrets, and sso.client_rotation (map(number)) is replaced by sso.clients (map(object({ version = number }))).
* **sso:** sso.directory_secret is removed along with the dex-directory container, the DEX_DIRECTORY_SECRET cluster var, and the sso output's directory_secret field; declare the upstream via sso.connectors instead, whose secrets fields become dex-<id>-<field> containers in modules/secrets, published through DEX_CONNECTORS.
* public_access_cidrs is gone and the public endpoint is now off by default. Set public_access = { enable = true, cidrs = [...] } to restore the previous posture.

### Features

* add the ECR artifact store and pull-through cache modules ([351e8a3](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/351e8a3757ea914867e74c08f122c4b2696e7c73))
* add the EKS cluster module with Cilium ENI and Karpenter ([1b50b55](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/1b50b5561f5290ed0e9badc6bcbc92f1b3ee7612))
* allow electing kube-prometheus-stack and auth-proxy ([79d3f5f](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/79d3f5f196192051f6944d055763342936d1f6be))
* **application:** drop node_groups; call modules/node-group beside the application ([5abe40f](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/5abe40fededc7ac447705961c435d478284abdab))
* **application:** follow a channel's newest immutable build ([49b1c1a](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/49b1c1a5231f8ab0cf45a0a27545373706bdfdbb))
* **application:** keep the seed under terraform and let semver bound edge ([49842d7](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/49842d761e937a4381d983f03e369b543996422f))
* **application:** let the seed follow a channel tag ([b03febe](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/b03febea4533f0f2cf6bfe1c5c39f69066c3c780))
* **artifact-store:** make artifact tags immutable except manifest channel tags ([11b1d21](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/11b1d219528ded33baa5eff0d7c6602e8dc54ca5))
* **artifact-store:** make every tag immutable and age out old builds ([055e5dd](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/055e5dd699c41d213917b0897e93ec4cea5fac46))
* **artifact-store:** narrow the pull and verify grants to account ids ([20a190d](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/20a190dbc88d42dd9e92ec64ba34bdd1424697b7))
* **artifact-store:** one path-scoped manifest publisher per repo ([8afafee](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/8afafee71b19c326f5fa8177cb6ae54be6cd3b47))
* **artifact-store:** replicate the store to replica_regions and drop the pull-through cache ([99819e8](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/99819e8a42481452fd10f1adbe57b33fd03dde6c))
* **dns:** publish per-flavour hosted zone ids as cluster vars ([c366e6b](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/c366e6beb42f0b4dcb8a8caef810035dc1d2bd6f))
* **dns:** support public and/or private hosted zone flavours ([01d9c8e](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/01d9c8e05555ff21a6310a50843dce41a947ae68))
* drop the staging channel and trust the release workflow on main ([4e876a7](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/4e876a75e49b03010632767ba74024bd844f3daa))
* elect agent harnesses and derive their secret-reader identities ([1eb16f1](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/1eb16f1aa84f9d6e5e29e93cf79f91b5bdbcc663))
* **flux-operator:** port the flux bootstrap chain to EKS ([17de4cc](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/17de4cc60b78b32b2e16c8a65bc4120bafa54f3a))
* **flux:** publish AGENT_EGRESS_POLICY pinned to cilium ([4f14f8b](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/4f14f8b32792b87ff8686b3617cd1cf6da3cf2a1))
* **flux:** publish COSIGN_PUBLIC_KEY for the manifests' keyed verifies ([46ba67b](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/46ba67b6baba91aa8a93028d7748701d26f031ee))
* **flux:** publish GATEWAY_API_CRDS from gateway.install_crds ([5c9f350](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/5c9f3507cce573663863d504ffa4aa3d5614e77d))
* **flux:** sync the release channel's newest immutable build ([69569a6](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/69569a60e2357256adaaf1038f991b8d1b7133d7))
* gate the public control-plane endpoint behind public_access.enable ([b023f07](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/b023f07edf9c9a6fe820c4748b2a6b40f5151bf9))
* generic cluster module with platform election and application seeds ([e01634d](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/e01634dd2868cf490b4ac2766221ad0f93e08478))
* internal gateway subnets and application-owned node groups ([afe102c](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/afe102c01b5a701142a7ad5e3f856c02afc3c6ea))
* **karpenter:** select a custom AMI by several names ([f485b6a](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/f485b6a722281b0b0aa51c012f11ccadc8bd46f5))
* **kms-signing-key:** add cosign signing key submodule ([cfc76e7](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/cfc76e736b2ab61d097badf483c33cbe3b708051))
* make the public zone unconditional and add gateway.private ([5ae0917](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/5ae091776f4d40772a2c28e8fb57d81cae8a8312))
* **network:** place the control-plane ENIs on control_plane_subnet_ids ([c62d715](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/c62d71502719fdfae909b6ea392294771a5dbb73))
* node-group submodule, extra node groups, prefixed names ([321be8a](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/321be8aaa625bd4bee68fdd21ce8dd28cfa4f6ad))
* **node-group:** add cilium_agent_taint ([e896ad1](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/e896ad1e6e236606419b97751917f54eb0a6aab9))
* **patchy:** add the evaluation-controller toggle ([f13264d](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/f13264dad6e4709a335d3a57e84a167a87492801))
* **patchy:** configure the claude runner's model provider via the egress-broker ([28b6f48](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/28b6f48d30a20f1b2aa225f3ca2a7f879195c91f))
* publish KARPENTER_NAMESPACE for the karpenter component ([5c74db5](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/5c74db5289747ed662f52672fea6c3b786e1cc48))
* **rbac:** support OIDC-only RBAC groups and kubectl-via-dex login ([7322446](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/73224463e8da683ef39158710411117bea866500))
* **secrets:** add durable module for out-of-band credential secrets ([0d9f59f](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/0d9f59f5a8303510205ee36828cc90842984bd2d))
* **sso-secrets:** replicate the secrets to replica_regions ([bb31b54](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/bb31b54942fee1c1faa4e8db0023f34c7440a1cd))
* **sso:** declare a single connector object with native config types ([2af96ce](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/2af96ce043e57eb681ff8e0e1e9513a44fac23cd))
* **sso:** make the dex connector-credential container optional ([176b3da](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/176b3da42d5cba99064b347d1a9dadec8319970d))
* **sso:** support arbitrary dex connectors via sso.connectors ([60f87a5](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/60f87a5429c093693f343f90cdb8a3cf7e80c7ed))
* standalone application module; dex clients move to DexClient CRs ([5892b39](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/5892b39460b33f3ac152afd1fb2f5b7758f406d0))
* support cosign KMS signing/verification as an alternative to keyless ([70e2436](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/70e2436c1c15c7a61026887e37c0476ae5b25331))
* support custom AMIs for node groups and Karpenter ([4a24ac9](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/4a24ac928881583a0b12ebe65e00abc7455be256))
* sync the per-cloud aws manifests tree ([162c63f](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/162c63ff1c7632d6e6a2d9c987de9c0ced38b9af))


### Bug Fixes

* **addons:** pin the add-on controllers to the system nodes ([63c7901](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/63c79013feb3ee0cf62c22b3dd6f90ed1984a64a))
* **application:** namespace the seed ResourceSet's FluxInstance dependency ([2615d20](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/2615d20cba7e59c33a76e02817fb0d8771f178b1))
* **application:** reference the manifest image by tag, not digest ([481521c](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/481521c1050446cc9ad69340b1743a1bbd862360))
* **cilium:** publish the cluster-specific cilium helm values as cluster vars ([1d92fa1](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/1d92fa112873c736dd7672ef40046ba9a9e4b248))
* delegate secrets-store file writes to the CSI driver ([a9a4826](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/a9a482686a2fdc7f106a7f082a703b14299a497e))
* **deps:** update bitwise-media-group/github-workflows action to v6.1.1 ([#12](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/12)) ([4561f56](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/4561f565f2034ac09b40be23b7e0795e3b15d630))
* **deps:** update bitwise-media-group/github-workflows action to v6.2.0 ([#16](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/16)) ([1af9551](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/1af9551c72907272ad1290a827f960a3731f1b2c))
* **deps:** update bitwise-media-group/github-workflows action to v6.3.0 ([#37](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/37)) ([5200645](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/5200645ca1ce7f455c29be15e35043fdf7f5409c))
* **deps:** update bitwise-media-group/github-workflows action to v7.0.1 ([#44](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/44)) ([ebb14a7](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/ebb14a7a2ec7cbc12ba6811a53c0897088414cfe))
* **deps:** update bitwise-media-group/github-workflows action to v8 ([#45](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/45)) ([f686f5f](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/f686f5f5282ac2722bd3b917de69b455103f4875))
* **deps:** update bitwise-media-group/github-workflows action to v8.0.1 ([#47](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/47)) ([19b925c](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/19b925c11a5d0d5fa84eaf61b7a6fb2f3f83b572))
* **deps:** update bitwise-media-group/github-workflows action to v8.1.0 ([#58](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/58)) ([a08806e](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/a08806e9b827ae83713de3275a34141af4470d78))
* **deps:** update bitwise-media-group/github-workflows action to v8.1.1 ([#64](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/64)) ([5e4c163](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/5e4c163f5535616cbaff63e79080ed646623e845))
* **deps:** update bitwise-media-group/github-workflows action to v8.3.0 ([#79](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/79)) ([e6d861c](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/e6d861c59ba0e28f97e4715e5a64e29e6cef2dbe))
* **deps:** update bitwise-media-group/github-workflows action to v8.4.0 ([#89](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/89)) ([058ed30](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/058ed30370f1ec3a147bb1a8c7f53f620545aef8))
* **deps:** update bitwise-media-group/github-workflows action to v8.5.0 ([#100](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/100)) ([1d9c0e9](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/1d9c0e98d8bf305db70d6571d85beff656633c30))
* **deps:** update bitwise-media-group/github-workflows action to v8.5.1 ([#115](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/115)) ([12e6a3c](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/12e6a3c1e3ba79671c2dbd609c1741c566be1ea8))
* exclude terraform 1.16.0 from required_version ([8463102](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/8463102a7cd08caf5de74d55cd32446d1c7304c3))
* **flux-operator:** ensure namespace exists before output ([8c5f73f](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/8c5f73fb4962c3827cbdcd4b66d20618b1931ad8))
* **flux-operator:** substitute cluster-vars into the sync Kustomization ([ea755a1](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/ea755a1e5b8f077249f23b5607bc44f6e4895084))
* **flux:** publish ARTIFACT_TAG_PROVIDER for RSIP tag listing ([3264ff8](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/3264ff8ece05f0f8da4279d5fa244ad0fc5b4120))
* **iam:** create replacement identities before destroying their predecessors ([688d09d](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/688d09d9514ecebc3d4b719154b884a34e67382e))
* **iam:** dedupe overlapping secret-reader derivations ([9ecebc3](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/9ecebc314e0005b5bf6e9ae980789a5b4d274195))
* **iam:** grant the EBS CSI driver its own Pod Identity association ([fa01fd0](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/fa01fd0353f6c04a427245985fccc575cb7a2eb7))
* **iam:** let the load balancer controller create the ELB service-linked role ([d5b9a63](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/d5b9a630e86921836985b8a9ce269375937810a1))
* **iam:** move secret-sync reader roles from Pod Identity to IRSA ([af19e86](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/af19e86c0f28489ee77211b990f27a9fc3f29e09))
* **karpenter:** scope controller IAM policy to Karpenter's reference grants ([7b733a3](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/7b733a340184a3ab4c47ba04654eaa09a7dcb8a7))
* **karpenter:** silence unused-declaration lint on the AMI name lookups ([0e71457](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/0e71457db972521dda975cdbf3928c97dff4c117))
* **karpenter:** tag only the node subnets for discovery ([94acd69](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/94acd69d0b78c72b35c51aa57ffa40144c7d083b))
* leave the eks-managed self egress rule to eks ([baee677](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/baee6777b7f70cf8f3eeff20c2d6b582a2716910))
* let restricted nodes reach s3, the vpc endpoints and each other ([65dd7c1](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/65dd7c1e8e0bef9936f8551d8c134f2344e38e3f))
* **node-group:** drop create_before_destroy so a cluster replacement can destroy first ([93434ce](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/93434ce6de59f3fe725602f45d009e736f9a617f))
* pull every bootstrap image from platform_registry ([b14ff06](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/b14ff06bd78457c57b72a23e10ef2e88d75f64be)), closes [#112](https://github.com/dmccaffery/terraform-aws-eks-flux/issues/112)
* replace em dashes with hyphens in IAM role descriptions ([0ce07a5](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/0ce07a5ee9b09013be1ac16cf8ac4195664a826f))
* reserve the karpenter, kube-prometheus-stack and auth-proxy names ([eeae84b](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/eeae84bbadac7bbfa3b3a893878efdaaa21e0908))
* **tests:** align the pod-identity asserts with the IRSA secret-reader split ([51287e6](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/51287e680e8ced921367e9248ce75fc9bbf6188c))
* **tests:** drop CLOUD and the vertex vars from the contract asserts ([a09709b](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/a09709b8f8f92e17f3a846494496b41ba1d05f2c))
* upgrade local-chart releases when their chart changes ([a68526f](https://github.com/dmccaffery/terraform-aws-eks-flux/commit/a68526f8ac6573de14e5b381eab20b73488a7c10))

## [0.2.1](https://github.com/bitwise-media-group/terraform-aws-eks-flux/compare/v0.2.0...v0.2.1) (2026-11-30)


### Bug Fixes

* **addons:** pin the add-on controllers to the system nodes ([63c7901](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/63c79013feb3ee0cf62c22b3dd6f90ed1984a64a))
* **deps:** update bitwise-media-group/github-workflows action to v8.5.0 ([#100](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/100)) ([1d9c0e9](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/1d9c0e98d8bf305db70d6571d85beff656633c30))
* reserve the karpenter, kube-prometheus-stack and auth-proxy names ([eeae84b](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/eeae84bbadac7bbfa3b3a893878efdaaa21e0908))
* upgrade local-chart releases when their chart changes ([a68526f](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/a68526f8ac6573de14e5b381eab20b73488a7c10))

## [0.2.0](https://github.com/bitwise-media-group/terraform-aws-eks-flux/compare/v0.1.0...v0.2.0) (2026-11-25)


### Features

* **karpenter:** select a custom AMI by several names ([f485b6a](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/f485b6a722281b0b0aa51c012f11ccadc8bd46f5))


### Bug Fixes

* **karpenter:** silence unused-declaration lint on the AMI name lookups ([0e71457](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/0e71457db972521dda975cdbf3928c97dff4c117))

## 0.1.0 (2026-11-19)


### ⚠ BREAKING CHANGES

* **application:** modules/application reconciles its seed on every apply. An application image must stop shipping flux/ copies of the <name>-manifests ResourceSetInputProvider and ResourceSet before the module is bumped, or the image's Kustomization and terraform fight over them. image.channel = "stable" with image.semver is now rejected.
* staging is no longer a channel; promotion_environment, staging_retention_count, signed_identity_subjects.manifests_edge and manifest_publishers[*].subjects are removed, and publishers are no longer trusted from release tags or the promotion environment. See docs/reference/migrating.md.
* **artifact-store:** new manifest repositories reject moving the edge, staging and stable tags; publishers must push immutable channel builds instead.
* **flux:** a cluster on the edge, staging or stable channel now follows the newest immutable build (edge: <base>-edge.<ts>.g<commit>, staging: X.Y.Z-staging.<ts>.g<commit>, stable: vX.Y.Z) instead of a moving channel tag, so the platform manifests must publish builds in that shape before clusters take this version, and their flux component must apply the same ref patch.
* **application:** image.tag (an exact, moving channel tag) is replaced by image.channel = "edge" | "staging" | "stable", which follows the channel's immutable builds. image.semver and image.channel are mutually exclusive; with neither the seed follows >=0.0.0 as before.
* **application:** modules/application no longer accepts node_groups. Call modules/node-group beside the application, fed from the cluster's application_target.
* network.restrict_default_security_group now requires network.endpoint_security_group_ids. The four per-port self egress rules are replaced by one all-traffic self rule.
* applications[*].dex_clients is removed. Applications ship DexClient objects in their own images, reconciled by the platform's dex-client-controller (flux-manifests must run it first). Applying deletes each application client's dex-client-<id> secret and its DEX_CLIENTS row; platform clients (flux-web, kubectl) are unchanged. See "Migrating from 4.x".
* var.patchy, var.stack_components, workload_identity.patchy_egress_broker and the patchy-status entry of sso.clients are removed; modules/secrets is renamed modules/sso-secrets and drops stack_components, agent_harnesses, claude_provider and every patchy container; flux.sync.url now defaults to oci://<registry>/manifests/platform and requires platform-manifests (flux-manifests) >= 4.0.0. The ordered cut-over of a running cluster is documented under "Migrating from 3.x" in both READMEs.
* **artifact-store:** github.manifests_id is replaced by github.manifest_publishers; the platform publisher role is renamed from <name>-manifest-publisher to <name>-<repo>-publisher (moved blocks keep it tracked, the name change replaces it) - update the platform repo's AWS_MANIFEST_PUBLISHER_ROLE from the manifest_publishers output.
* system_node_pool is renamed to system_node_group with no moved blocks, so node groups are recreated on the next apply; the cluster IAM role rename changes role_arn, which forces replacement of the EKS cluster itself.
* dns.public_zone is removed (the public zone is always required when dns.zone_name is set), the dns output no longer carries zone_id (use zone_ids.public / zone_ids.private), and the DNS_ZONE_ID cluster var is no longer published (flux-manifests now consumes the per-flavour ids).
* **iam:** the secret-sync contract changed sides together -- requires a flux-manifests release with the IRSA sync dialect (sync KSA eks.amazonaws.com/role-arn annotations composed from SECRETS_ROLE_PREFIX, usePodIdentity "false", sts.amazonaws.com token audience).
* requires flux-manifests >= 3.0.0, whose artifact ships the aws/google/common trees; the old single ./stack entrypoint no longer exists there. Clusters applying this version sync sync.path "aws" -- pin flux.sync.path explicitly only to override the tree.
* **sso:** sso.connectors (map) is replaced by sso.connector (a single object; id optional, defaulting to type) in the root module, examples/complete, and modules/secrets, and sso.client_rotation (map(number)) is replaced by sso.clients (map(object({ version = number }))).
* **sso:** sso.directory_secret is removed along with the dex-directory container, the DEX_DIRECTORY_SECRET cluster var, and the sso output's directory_secret field; declare the upstream via sso.connectors instead, whose secrets fields become dex-<id>-<field> containers in modules/secrets, published through DEX_CONNECTORS.
* public_access_cidrs is gone and the public endpoint is now off by default. Set public_access = { enable = true, cidrs = [...] } to restore the previous posture.

### Features

* add the ECR artifact store and pull-through cache modules ([351e8a3](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/351e8a3757ea914867e74c08f122c4b2696e7c73))
* add the EKS cluster module with Cilium ENI and Karpenter ([1b50b55](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/1b50b5561f5290ed0e9badc6bcbc92f1b3ee7612))
* allow electing kube-prometheus-stack and auth-proxy ([79d3f5f](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/79d3f5f196192051f6944d055763342936d1f6be))
* **application:** drop node_groups; call modules/node-group beside the application ([5abe40f](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/5abe40fededc7ac447705961c435d478284abdab))
* **application:** follow a channel's newest immutable build ([49b1c1a](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/49b1c1a5231f8ab0cf45a0a27545373706bdfdbb))
* **application:** keep the seed under terraform and let semver bound edge ([49842d7](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/49842d761e937a4381d983f03e369b543996422f))
* **application:** let the seed follow a channel tag ([b03febe](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/b03febea4533f0f2cf6bfe1c5c39f69066c3c780))
* **artifact-store:** make artifact tags immutable except manifest channel tags ([11b1d21](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/11b1d219528ded33baa5eff0d7c6602e8dc54ca5))
* **artifact-store:** make every tag immutable and age out old builds ([055e5dd](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/055e5dd699c41d213917b0897e93ec4cea5fac46))
* **artifact-store:** narrow the pull and verify grants to account ids ([20a190d](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/20a190dbc88d42dd9e92ec64ba34bdd1424697b7))
* **artifact-store:** one path-scoped manifest publisher per repo ([8afafee](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/8afafee71b19c326f5fa8177cb6ae54be6cd3b47))
* **artifact-store:** replicate the store to replica_regions and drop the pull-through cache ([99819e8](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/99819e8a42481452fd10f1adbe57b33fd03dde6c))
* **dns:** publish per-flavour hosted zone ids as cluster vars ([c366e6b](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/c366e6beb42f0b4dcb8a8caef810035dc1d2bd6f))
* **dns:** support public and/or private hosted zone flavours ([01d9c8e](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/01d9c8e05555ff21a6310a50843dce41a947ae68))
* drop the staging channel and trust the release workflow on main ([4e876a7](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/4e876a75e49b03010632767ba74024bd844f3daa))
* elect agent harnesses and derive their secret-reader identities ([1eb16f1](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/1eb16f1aa84f9d6e5e29e93cf79f91b5bdbcc663))
* **flux-operator:** port the flux bootstrap chain to EKS ([17de4cc](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/17de4cc60b78b32b2e16c8a65bc4120bafa54f3a))
* **flux:** publish AGENT_EGRESS_POLICY pinned to cilium ([4f14f8b](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/4f14f8b32792b87ff8686b3617cd1cf6da3cf2a1))
* **flux:** publish COSIGN_PUBLIC_KEY for the manifests' keyed verifies ([46ba67b](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/46ba67b6baba91aa8a93028d7748701d26f031ee))
* **flux:** publish GATEWAY_API_CRDS from gateway.install_crds ([5c9f350](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/5c9f3507cce573663863d504ffa4aa3d5614e77d))
* **flux:** sync the release channel's newest immutable build ([69569a6](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/69569a60e2357256adaaf1038f991b8d1b7133d7))
* gate the public control-plane endpoint behind public_access.enable ([b023f07](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/b023f07edf9c9a6fe820c4748b2a6b40f5151bf9))
* generic cluster module with platform election and application seeds ([e01634d](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/e01634dd2868cf490b4ac2766221ad0f93e08478))
* internal gateway subnets and application-owned node groups ([afe102c](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/afe102c01b5a701142a7ad5e3f856c02afc3c6ea))
* **kms-signing-key:** add cosign signing key submodule ([cfc76e7](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/cfc76e736b2ab61d097badf483c33cbe3b708051))
* make the public zone unconditional and add gateway.private ([5ae0917](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/5ae091776f4d40772a2c28e8fb57d81cae8a8312))
* **network:** place the control-plane ENIs on control_plane_subnet_ids ([c62d715](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/c62d71502719fdfae909b6ea392294771a5dbb73))
* node-group submodule, extra node groups, prefixed names ([321be8a](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/321be8aaa625bd4bee68fdd21ce8dd28cfa4f6ad))
* **node-group:** add cilium_agent_taint ([e896ad1](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/e896ad1e6e236606419b97751917f54eb0a6aab9))
* **patchy:** add the evaluation-controller toggle ([f13264d](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/f13264dad6e4709a335d3a57e84a167a87492801))
* **patchy:** configure the claude runner's model provider via the egress-broker ([28b6f48](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/28b6f48d30a20f1b2aa225f3ca2a7f879195c91f))
* publish KARPENTER_NAMESPACE for the karpenter component ([5c74db5](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/5c74db5289747ed662f52672fea6c3b786e1cc48))
* **rbac:** support OIDC-only RBAC groups and kubectl-via-dex login ([7322446](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/73224463e8da683ef39158710411117bea866500))
* **secrets:** add durable module for out-of-band credential secrets ([0d9f59f](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/0d9f59f5a8303510205ee36828cc90842984bd2d))
* **sso-secrets:** replicate the secrets to replica_regions ([bb31b54](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/bb31b54942fee1c1faa4e8db0023f34c7440a1cd))
* **sso:** declare a single connector object with native config types ([2af96ce](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/2af96ce043e57eb681ff8e0e1e9513a44fac23cd))
* **sso:** make the dex connector-credential container optional ([176b3da](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/176b3da42d5cba99064b347d1a9dadec8319970d))
* **sso:** support arbitrary dex connectors via sso.connectors ([60f87a5](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/60f87a5429c093693f343f90cdb8a3cf7e80c7ed))
* standalone application module; dex clients move to DexClient CRs ([5892b39](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/5892b39460b33f3ac152afd1fb2f5b7758f406d0))
* support cosign KMS signing/verification as an alternative to keyless ([70e2436](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/70e2436c1c15c7a61026887e37c0476ae5b25331))
* support custom AMIs for node groups and Karpenter ([4a24ac9](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/4a24ac928881583a0b12ebe65e00abc7455be256))
* sync the per-cloud aws manifests tree ([162c63f](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/162c63ff1c7632d6e6a2d9c987de9c0ced38b9af))


### Bug Fixes

* **application:** namespace the seed ResourceSet's FluxInstance dependency ([2615d20](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/2615d20cba7e59c33a76e02817fb0d8771f178b1))
* **application:** reference the manifest image by tag, not digest ([481521c](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/481521c1050446cc9ad69340b1743a1bbd862360))
* **cilium:** publish the cluster-specific cilium helm values as cluster vars ([1d92fa1](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/1d92fa112873c736dd7672ef40046ba9a9e4b248))
* delegate secrets-store file writes to the CSI driver ([a9a4826](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/a9a482686a2fdc7f106a7f082a703b14299a497e))
* **deps:** update bitwise-media-group/github-workflows action to v6.1.1 ([#12](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/12)) ([4561f56](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/4561f565f2034ac09b40be23b7e0795e3b15d630))
* **deps:** update bitwise-media-group/github-workflows action to v6.2.0 ([#16](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/16)) ([1af9551](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/1af9551c72907272ad1290a827f960a3731f1b2c))
* **deps:** update bitwise-media-group/github-workflows action to v6.3.0 ([#37](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/37)) ([5200645](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/5200645ca1ce7f455c29be15e35043fdf7f5409c))
* **deps:** update bitwise-media-group/github-workflows action to v7.0.1 ([#44](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/44)) ([ebb14a7](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/ebb14a7a2ec7cbc12ba6811a53c0897088414cfe))
* **deps:** update bitwise-media-group/github-workflows action to v8 ([#45](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/45)) ([f686f5f](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/f686f5f5282ac2722bd3b917de69b455103f4875))
* **deps:** update bitwise-media-group/github-workflows action to v8.0.1 ([#47](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/47)) ([19b925c](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/19b925c11a5d0d5fa84eaf61b7a6fb2f3f83b572))
* **deps:** update bitwise-media-group/github-workflows action to v8.1.0 ([#58](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/58)) ([a08806e](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/a08806e9b827ae83713de3275a34141af4470d78))
* **deps:** update bitwise-media-group/github-workflows action to v8.1.1 ([#64](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/64)) ([5e4c163](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/5e4c163f5535616cbaff63e79080ed646623e845))
* **deps:** update bitwise-media-group/github-workflows action to v8.3.0 ([#79](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/79)) ([e6d861c](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/e6d861c59ba0e28f97e4715e5a64e29e6cef2dbe))
* **deps:** update bitwise-media-group/github-workflows action to v8.4.0 ([#89](https://github.com/bitwise-media-group/terraform-aws-eks-flux/issues/89)) ([058ed30](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/058ed30370f1ec3a147bb1a8c7f53f620545aef8))
* exclude terraform 1.16.0 from required_version ([8463102](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/8463102a7cd08caf5de74d55cd32446d1c7304c3))
* **flux-operator:** ensure namespace exists before output ([8c5f73f](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/8c5f73fb4962c3827cbdcd4b66d20618b1931ad8))
* **flux-operator:** substitute cluster-vars into the sync Kustomization ([ea755a1](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/ea755a1e5b8f077249f23b5607bc44f6e4895084))
* **flux:** publish ARTIFACT_TAG_PROVIDER for RSIP tag listing ([3264ff8](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/3264ff8ece05f0f8da4279d5fa244ad0fc5b4120))
* **iam:** create replacement identities before destroying their predecessors ([688d09d](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/688d09d9514ecebc3d4b719154b884a34e67382e))
* **iam:** dedupe overlapping secret-reader derivations ([9ecebc3](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/9ecebc314e0005b5bf6e9ae980789a5b4d274195))
* **iam:** grant the EBS CSI driver its own Pod Identity association ([fa01fd0](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/fa01fd0353f6c04a427245985fccc575cb7a2eb7))
* **iam:** let the load balancer controller create the ELB service-linked role ([d5b9a63](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/d5b9a630e86921836985b8a9ce269375937810a1))
* **iam:** move secret-sync reader roles from Pod Identity to IRSA ([af19e86](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/af19e86c0f28489ee77211b990f27a9fc3f29e09))
* **karpenter:** scope controller IAM policy to Karpenter's reference grants ([7b733a3](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/7b733a340184a3ab4c47ba04654eaa09a7dcb8a7))
* **karpenter:** tag only the node subnets for discovery ([94acd69](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/94acd69d0b78c72b35c51aa57ffa40144c7d083b))
* leave the eks-managed self egress rule to eks ([baee677](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/baee6777b7f70cf8f3eeff20c2d6b582a2716910))
* let restricted nodes reach s3, the vpc endpoints and each other ([65dd7c1](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/65dd7c1e8e0bef9936f8551d8c134f2344e38e3f))
* **node-group:** drop create_before_destroy so a cluster replacement can destroy first ([93434ce](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/93434ce6de59f3fe725602f45d009e736f9a617f))
* replace em dashes with hyphens in IAM role descriptions ([0ce07a5](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/0ce07a5ee9b09013be1ac16cf8ac4195664a826f))
* **tests:** align the pod-identity asserts with the IRSA secret-reader split ([51287e6](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/51287e680e8ced921367e9248ce75fc9bbf6188c))
* **tests:** drop CLOUD and the vertex vars from the contract asserts ([a09709b](https://github.com/bitwise-media-group/terraform-aws-eks-flux/commit/a09709b8f8f92e17f3a846494496b41ba1d05f2c))
