# kustomize

Container image for [kustomize](https://github.com/kubernetes-sigs/kustomize)

## Usage

```shell
docker run --rm -v $(pwd):/workspace ghcr.io/harryzcy/kustomize build .
```

## Verification

Images built from `main` carry a signed build provenance attestation:

```shell
gh attestation verify oci://ghcr.io/harryzcy/kustomize:latest \
  --repo harryzcy/container-images
```
