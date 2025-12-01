# my-sigstore

- SLSA ( Supply chain Levels for Software Artifacts )
  - https://blog.stephane-robert.info/docs/securiser/supply-chain/slsa/
  - https://blog.stephane-robert.info/post/devops-cosign-rekor-private/

```
cosign sign --key hashivault://mon-vault/ma-clé mon-registry/mon-image:latest

cosign verify --key hashivault://mon-vault/ma-clé mon-registry/mon-image:latest

```

# Installation
- https://blog.sigstore.dev/a-guide-to-running-sigstore-locally-f312dfac0682/
- https://github.com/tstromberg/sigstore-the-local-way

- https://github.com/sigstore/helm-charts
- https://github.com/sigstore/cosign
```
helm search repo sigstore
NAME                            CHART VERSION   APP VERSION     DESCRIPTION
sigstore/sigstore-prober        0.1.7           0.7.29          Sigstore API Endpoint Prober
sigstore/common                 0.1.3                           A Library Helm Chart containing common logic fo...
sigstore/cosigned               0.1.23          1.8.0           The Helm chart for Cosigned
sigstore/ctlog                  0.2.65          0.7.25          Certificate Log
sigstore/fulcio                 2.6.15          1.8.2           Fulcio is a free code signing Certificate Autho...
sigstore/policy-controller      0.10.6          0.13.1          The Helm chart for Policy  Controller
sigstore/rekor                  1.7.5           1.4.3           Part of the sigstore project, Rekor is a timest...
sigstore/rekor-tiles            1.0.4           2.0.1           Part of the sigstore project, Rekor v2 (Rekor o...
sigstore/scaffold               0.6.97                          Scaffolding the components of the sigstore arch...
sigstore/trillian               0.3.13          1.7.2           Trillian is a log that stores an accurate, immu...
sigstore/tsa                    2.0.1           2.0.2           Timestamp Authority issuing RFC3161 signed time...
sigstore/tuf                    0.1.28          0.7.25          A framework for securing software update system...
sigstore/updatetree             0.0.21          0.7.25          Update the status of an existing Trillian tree


helm show values sigstore/scaffold > values.yaml


helm upgrade -n sigstore --create-namespace -i cosigned sigstore/cosigned

```

# Integration
- https://pulpproject.org/pulp_container/docs/user/guides/manage-cosign-signature/
- https://docs.apps.rancher.io/howto-guides/verify-signatures-with-cosign/
- https://www.vcluster.com/blog/sigstore-policy-controller-and-vcluster
- https://pypi.org/project/sigstore/
- https://gitlab.com/gitlab-org/software-supply-chain-security/tools/sigstore-local/-/tree/main
- https://edu.chainguard.dev/open-source/sigstore/policy-controller/how-to-install-policy-controller/
- https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/nodes/nodes-sigstore-using#nodes-sigstore-using
- https://docs.keyfactor.com/signserver/7.0/tutorial-signserver-container-signing-with-cosign
- ...
