# cnp-flux-config
Flux v2 config for CFT AKS clusters

## Repo Structure

Please see [Repo setup](docs/repo-setup.md) for details on how this repo is organized and meant to work.

## Jenkins GitHub Apps

Jenkins GitHub App credentials are configured in [apps/jenkins/jenkins/jenkins.yaml](apps/jenkins/jenkins/jenkins.yaml). App IDs and private-key secrets are supplied through Jenkins/JCasC variables.

| Jenkins credential | Usage |
| --- | --- |
| `hmcts-jenkins-cnp` | CNP Jenkins seed checkout and existing Jenkins configuration use |
| `hmcts-jenkins-cft` | CFT Jenkins sandbox pipeline testing |
| `hmcts-jenkins-rpe` | Reserved RPE credential; currently unused |
| `hmcts-jenkins-a-to-c` | HMCTS organisation-folder discovery for repositories A to C |
| `hmcts-jenkins-d-to-i` | HMCTS organisation-folder discovery for repositories D to I |
| `hmcts-jenkins-j-to-z` | HMCTS organisation-folder discovery for repositories J to Z |
| `hmcts-jenkins-a-to-c-2` | Secondary app in the A-to-C GitHub App pool |
| `hmcts-jenkins-a-to-c-3` | Tertiary app in the A-to-C GitHub App pool |
| `hmcts-jenkins-d-to-i-2` | Secondary app in the D-to-I GitHub App pool |
| `hmcts-jenkins-d-to-i-3` | Tertiary app in the D-to-I GitHub App pool |
| `hmcts-jenkins-j-to-z-2` | Secondary app in the J-to-Z GitHub App pool |
| `hmcts-jenkins-j-to-z-3` | Tertiary app in the J-to-Z GitHub App pool |
| `hmcts-jenkins-allowed-branches` | GitHub App used to check allowed Infrastructure library branches |
| `hmcts-jenkins-tag-verification` | GitHub App used to verify library tags |
| `hmcts-jenkins-ssh-tf-fallback` | Read-only GitHub App used for SSH-to-HTTPS Terraform module fallback |

## Adding an app to flux

- All App deployments are managed through `HelmRelease` manifests.
- Any new/existing application that is getting added to an environment for the first time should use [Flux v2](docs/app-deployment-v2.md).

## Encrypting Secrets With Sops

Secrets can be stored in this repository but they must be encrypted using the SOPS tool.

[Click here for info on how to setup SOPS](docs/secrets-sops-encryption.md).

## Preventing commit of secrets

To prevent unencrypted secrets being committed to this repository, a pre-commit hook has been provided via `.pre-commit-config.yaml`

To install it, run `brew install pre-commit` and then `pre-commit install` on macOS or Linux (with homebrew).

On the first commit after installing, `pyyaml` will be downloaded and installed to parse the yaml files in the repo.

This will take a bit longer than normal to install but future commits should take place at the normal speed.

This hook will also run as a github action to ensure bypass has not occurred.

The action can be found at [sops-secrets](.github/workflows/sops-secrets.yml)

### SOPs

Sops fails linting by default as we require 2 spaces while it uses 4 spaces.
You can use `yq` to fix this:

```
yq eval -I 2 --inplace apps/mi/mi-adf-shir/sbox/mi-adf-auth-values.enc.yaml
```

upstream issue: https://github.com/mozilla/sops/issues/900

## Rebooting nodes with kured

[Documentation](docs/reboot-node-using-kured.md)

## Upgrading flux v2

Update `flux` cli in your local and run 
 ```bash
flux install --export > apps/flux-system/base/gotk-components.yaml
flux install --export --components source-controller,kustomize-controller,helm-controller,notification-controller,image-reflector-controller,image-automation-controller > apps/flux-system/ptl-intsvc/base/gotk-components.yaml 
```

As Flux in PTL makes use of optional GOTK image automation components, we generate a second `gotk-components.yaml` file just for PTL. Information about Flux GOTK components can be found [here](https://fluxcd.io/flux/components/). 

Both files are maintained by Renovate after generation.
 