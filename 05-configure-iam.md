# Configure IAM permissions with the Nebius CLI

| Setup | Supplied |
|---|---|
| Identities | An administrator of projects A and B, and an operator with viewer access to A only |
| Compute | One subnet per project in the same region, and an Ubuntu image ID |
| Guest access | A project B security group allowing SSH from the lab client and an SSH key pair |
| Cost | CPU VMs and their boot disks. [Nebius pricing](https://nebius.com/prices) |

## Task 1. Set up the administrator profile and create a VM

~~~bash
export ADMIN='<admin-profile>'
export OPERATOR='<operator-profile>'
export PROJECT_A='<project-a-id>'
export PROJECT_B='<project-b-id>'
export SUBNET_A='<subnet-a-id>'
export SUBNET_B='<subnet-b-id>'
export IMAGE_ID='<ubuntu-image-id>'
~~~

If you received training credentials rather than a local profile, create the profile with `nebius profile create "$ADMIN" --parent-id "$PROJECT_A"` and sign in.

~~~bash
nebius --profile "$ADMIN" iam whoami

nebius --profile "$ADMIN" compute instance create --parent-id "$PROJECT_A" \
  --name lab-1 --resources-platform cpu-d3 --resources-preset 4vcpu-16gb \
  --boot-disk-attach-mode read_write --boot-disk-managed-disk-name lab-1-boot \
  --boot-disk-managed-disk-type network_ssd --boot-disk-managed-disk-size-gibibytes 50 \
  --boot-disk-managed-disk-source-image-id "$IMAGE_ID" \
  --network-interfaces "[{\"name\":\"eth0\",\"subnet_id\":\"$SUBNET_A\",\"ip_address\":{}}]"
~~~

Copy the VM ID. List the VMs in project A and find `lab-1`.

~~~bash
nebius --profile "$ADMIN" compute instance list --parent-id "$PROJECT_A" --all
~~~

## Task 2. Switch to the operator profile

Create the operator profile if needed with `nebius profile create "$OPERATOR" --parent-id "$PROJECT_A"`. Sign in with the operator credentials.

~~~bash
nebius --profile "$OPERATOR" iam whoami
nebius --profile "$OPERATOR" compute instance list --parent-id "$PROJECT_A" --all
~~~

Copy the operator's `tenant_user_account_id` from the training tenant entry in `whoami`. The operator can see `lab-1`. Now try to create a VM as the operator in the same project.

~~~bash
nebius --profile "$OPERATOR" compute instance create --parent-id "$PROJECT_A" \
  --name lab-viewer-check --resources-platform cpu-d3 --resources-preset 4vcpu-16gb \
  --boot-disk-attach-mode read_write --boot-disk-managed-disk-name lab-viewer-check-boot \
  --boot-disk-managed-disk-type network_ssd --boot-disk-managed-disk-size-gibibytes 50 \
  --boot-disk-managed-disk-source-image-id "$IMAGE_ID" \
  --network-interfaces "[{\"name\":\"eth0\",\"subnet_id\":\"$SUBNET_A\",\"ip_address\":{}}]"
~~~

The command returns `PermissionDenied`.

## Task 3. Give the operator read access to project B

~~~bash
nebius --profile "$OPERATOR" compute instance list --parent-id "$PROJECT_B" --all
~~~

The operator receives `PermissionDenied`. Use the administrator profile to create the project B reader group.

~~~bash
nebius --profile "$ADMIN" iam group create --parent-id "$PROJECT_B" --name lab-readers
~~~

Copy the group ID and give it the `viewer` role for project B. Add the operator to the group.

~~~bash
export READER_GROUP='<lab-readers-id>'
export OPERATOR_ID='<operator-tenant-user-account-id>'

nebius --profile "$ADMIN" iam access-permit create \
  --parent-id "$READER_GROUP" --resource-id "$PROJECT_B" --role viewer

nebius --profile "$ADMIN" iam group-membership create \
  --parent-id "$READER_GROUP" --member-id "$OPERATOR_ID"
~~~

## Task 4. Test viewer access, then grant editor access

~~~bash
nebius --profile "$OPERATOR" compute instance list --parent-id "$PROJECT_B" --all
~~~

The inventory request succeeds, even if the list is empty. Try to create `lab-2`.

~~~bash
nebius --profile "$OPERATOR" compute instance create --parent-id "$PROJECT_B" \
  --name lab-2 --resources-platform cpu-d3 --resources-preset 4vcpu-16gb \
  --boot-disk-attach-mode read_write --boot-disk-managed-disk-name lab-2-boot \
  --boot-disk-managed-disk-type network_ssd --boot-disk-managed-disk-size-gibibytes 50 \
  --boot-disk-managed-disk-source-image-id "$IMAGE_ID" \
  --network-interfaces "[{\"name\":\"eth0\",\"subnet_id\":\"$SUBNET_B\",\"ip_address\":{}}]"
~~~

The create request returns `PermissionDenied`. Review `viewer` and `editor` in the [Compute permissions table](https://docs.nebius.com/iam/authorization/roles#general-roles). Create the project B writer group.

~~~bash
nebius --profile "$ADMIN" iam group create --parent-id "$PROJECT_B" --name lab-writers
~~~

~~~bash
export WRITER_GROUP='<lab-writers-id>'

nebius --profile "$ADMIN" iam access-permit create \
  --parent-id "$WRITER_GROUP" --resource-id "$PROJECT_B" --role editor

nebius --profile "$ADMIN" iam group-membership create \
  --parent-id "$WRITER_GROUP" --member-id "$OPERATOR_ID"
~~~

Repeat the `lab-2` create command. It now succeeds. Copy its VM ID and verify that `lab-2` appears in project B.

~~~bash
nebius --profile "$OPERATOR" compute instance list --parent-id "$PROJECT_B" --all
~~~

## Task 5. Create a service account

~~~bash
nebius --profile "$ADMIN" iam service-account create --parent-id "$PROJECT_B" --name lab-worker
nebius --profile "$ADMIN" iam service-account list --parent-id "$PROJECT_B" --all
~~~

Find `lab-worker` and copy its ID.

## Task 6. Give the service account access and attach it to a VM

~~~bash
export SA_ID='<lab-worker-id>'
export SSH_GROUP_ID='<project-b-ssh-group-id>'

nebius --profile "$ADMIN" iam group-membership create \
  --parent-id "$WRITER_GROUP" --member-id "$SA_ID"
~~~

Create `cloud-init.yaml`. Replace the placeholder with your SSH **public** key.

~~~yaml
#cloud-config
users:
  - name: labuser
    shell: /bin/bash
    ssh_authorized_keys:
      - <ssh-public-key>
~~~

~~~bash
nebius --profile "$ADMIN" compute instance create --parent-id "$PROJECT_B" \
  --name lab-3 --resources-platform cpu-d3 --resources-preset 4vcpu-16gb \
  --boot-disk-attach-mode read_write --boot-disk-managed-disk-name lab-3-boot \
  --boot-disk-managed-disk-type network_ssd --boot-disk-managed-disk-size-gibibytes 50 \
  --boot-disk-managed-disk-source-image-id "$IMAGE_ID" \
  --service-account-id "$SA_ID" --cloud-init-user-data "$(cat cloud-init.yaml)" \
  --network-interfaces "[{\"name\":\"eth0\",\"subnet_id\":\"$SUBNET_B\",\"ip_address\":{},\"public_ip_address\":{},\"security_groups\":[{\"id\":\"$SSH_GROUP_ID\"}]}]"
~~~

Copy the VM ID and public IP of `lab-3`. Its specification shows the service-account ID.

## Task 7. Test the service account from the VM

~~~bash
ssh -i '<private-key-path>' labuser@'<lab-3-public-ip>'
~~~

On the VM, run `whoami`. Check that the identity is `lab-worker`. Set the project, subnet and image values used above, then create `lab-4`.

~~~bash
nebius iam whoami

export PROJECT_B='<project-b-id>'
export SUBNET_B='<subnet-b-id>'
export IMAGE_ID='<ubuntu-image-id>'

nebius compute instance create --parent-id "$PROJECT_B" \
  --name lab-4 --resources-platform cpu-d3 --resources-preset 4vcpu-16gb \
  --boot-disk-attach-mode read_write --boot-disk-managed-disk-name lab-4-boot \
  --boot-disk-managed-disk-type network_ssd --boot-disk-managed-disk-size-gibibytes 50 \
  --boot-disk-managed-disk-source-image-id "$IMAGE_ID" \
  --network-interfaces "[{\"name\":\"eth0\",\"subnet_id\":\"$SUBNET_B\",\"ip_address\":{}}]"

nebius compute instance list --parent-id "$PROJECT_B" --all
exit
~~~

Find `lab-4` in project B and copy its ID.

## End the lab

On your workstation, delete the four VMs, the two groups created during the lab and the service account.

~~~bash
nebius --profile "$ADMIN" compute instance delete --id '<lab-1-id>'
nebius --profile "$ADMIN" compute instance delete --id '<lab-2-id>'
nebius --profile "$ADMIN" compute instance delete --id '<lab-3-id>'
nebius --profile "$ADMIN" compute instance delete --id '<lab-4-id>'
nebius --profile "$ADMIN" iam group delete --id "$READER_GROUP"
nebius --profile "$ADMIN" iam group delete --id "$WRITER_GROUP"
nebius --profile "$ADMIN" iam service-account delete --id "$SA_ID"
~~~
