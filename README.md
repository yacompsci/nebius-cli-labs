# Nebius CLI labs

Open the table and follow the column for the environment your organizer supplies. The full labs use a prepared Nebius AI Cloud training project, or a pair of training projects for IAM. The emulator lets you practice the API steps listed below.

## Start here

Use a Bash terminal with the Nebius CLI. The checks used CLI `0.12.325`. Get your profile name and project ID from the organizer. Fill them in below and check the endpoint and identity before creating resources. [Install the CLI](https://docs.nebius.com/cli/install)

~~~bash
export PROFILE='<lab-profile>'
export PROJECT_ID='<lab-project-id>'
nebius version
nebius --profile "$PROFILE" config get endpoint
nebius --profile "$PROFILE" iam whoami
~~~

For an emulator run, check the endpoint and identity from the terminal you will use for the lab. A hosted emulator requires access to its API and sign-in addresses. The emulator returns sample public IPs. Skip the `ssh`, `curl` and `ping` commands for those IPs.

| Lab | Run in the emulator | Expected result in Nebius Cloud |
|---|---|---|
| [01. Restore HTTP access](01-restore-http-access.md) | Use the `nebius` commands to find `cli-web`, add the TCP 80 rule and delete it. | SSH into the Ubuntu VM and install nginx. From the terminal, `curl` times out, returns the nginx page after the rule is added, and times out after deletion. |
| [02. Test two network policies](02-test-network-policies.md) | Run Tasks 1 through 7 and the cleanup with prepared lab resources. Read two `ALLOW` rules and two `DENY` rules. Skip Task 8. | `lnet-vm` replies to `ping`. The probe to `pnet-vm` times out. |
| [03. Create two VPCs](03-create-two-vpcs.md) | Use Cloud for this lab. The custom `/28` subnet in Task 2 returns `FailedPrecondition`. Deleting a security group also returns an error. | Create networks, subnets, rules and two VMs. Check that `lnet-vm` replies and the probe to `pnet-vm` times out. |
| [04. Create Kubernetes with CLI and Terraform](04-kubernetes-cli-and-terraform.md) | In Task 1, the CLI creates and deletes cluster and node-group records. The worker reports `PROVISIONING` and `get-credentials` returns `cluster has empty endpoint`. Skip the credentials, `kubectl` and HTTP steps. Run all of Task 2 with the emulator endpoint in `terraform.tfvars` and a trusted emulator CA. Terraform adds two resources and destroys both. | Provision a worker, deploy nginx and read `Release v1 from Kubernetes`. Recreate the infrastructure with Terraform and destroy it. |
| [05. Configure IAM permissions](05-configure-iam.md) | Use Nebius Cloud for this lab. | As the operator, observe the denied calls, then repeat them after granting viewer and editor. On `lab-3`, use the attached service account to create `lab-4`. |

## Set up a session

For the full labs, give each learner a dedicated training project or project pair and the public IPv4 CIDR of their lab terminal. Equip the terminal with `ssh`, `curl` and `ping`. Use separate projects or reset the resources between 02 and 03, which use the same resource names. Provide the SSH key path through the lab environment.

| Lab | Prepare before handing out the lab |
|---|---|
| 01 | An Ubuntu VM named `cli-web` with a public IP, SSH username and key, an attached security group that permits SSH from the lab client, and egress for package downloads. Start with TCP 80 closed. |
| 02 | VPCs `labnet` and `privatenet`, subnets `labnet-sub` and `private-sub`, and VMs `lnet-vm` and `pnet-vm` with public IPs. Attach `labnet-sg` and `privatenet-sg` to the respective VMs. Start with empty groups. |
| 03 | A fresh project, IDs of the private pools containing `10.0.0.0/28` and `10.1.0.0/28`, a public pool usable by both networks, an Ubuntu image ID, capacity for two `cpu-d3` VMs and console access. |
| 04 | A project with a subnet ID, Managed Kubernetes 1.35 and capacity for one `cpu-d3` worker. Install `kubectl`, `curl` and Terraform `1.13.4` in the terminal. The lab pins Nebius provider `0.6.61`. |
| 05 | Two projects in one tenant and region, one subnet per project, an Ubuntu image ID and a project B security group with SSH ingress and API egress. Allow one `cpu-d3` VM in A and three in B. Give the learner an admin profile for both projects and a separate operator profile with viewer access to A and no access to B. |

For an emulator session, supply a reachable API endpoint and a configured practice profile. If learners sign in from their own terminals, provide the practice sign-in address and the CA they need to trust. Prepare the resource records named in 01 and 02. Use `192.0.2.10/32` as the sample client CIDR. For 04, supply a project and subnet. In `terraform.tfvars`, enter those IDs and use the practice profile endpoint shown above for `api_endpoint`.

## Verification

The API steps in 01 and 02 passed on emulator revision `817c9e1d` running locally in Docker. Terraform `init`, `plan`, `apply` and `destroy` also passed. The Kubernetes manifest rolled out and returned the expected text on a local kind cluster. Live SSH, ICMP, Managed Kubernetes and IAM outcomes still need a dry run in the training projects before a learner session.
