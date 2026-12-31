# Test two network access policies

| Network | Subnet | Prepared VM | Attached security group |
|---|---|---|---|
| `labnet` | `labnet-sub` | `lnet-vm` | `labnet-sg` |
| `privatenet` | `private-sub` | `pnet-vm` | `privatenet-sg` |

Both VMs have public IP addresses. Your training session supplies the profile, project ID, and IPv4 CIDR for your test client. The VMs run as training resources. [Nebius pricing](https://nebius.com/prices)

## Task 1. List and describe the networks

~~~bash
export PROFILE='<training-profile>'
export PROJECT_ID='<project-id>'
export CLIENT_CIDR='<lab-client-ip/32>'

nebius --profile "$PROFILE" vpc network list --parent-id "$PROJECT_ID" --all
~~~

Copy the IDs of `labnet` and `privatenet`, then describe each network.

~~~bash
export LABNET_ID='<labnet-id>'
export PRIVATENET_ID='<privatenet-id>'

nebius --profile "$PROFILE" vpc network get --id "$LABNET_ID"
nebius --profile "$PROFILE" vpc network get --id "$PRIVATENET_ID"
~~~

## Task 2. List the subnets

~~~bash
nebius --profile "$PROFILE" vpc subnet list --parent-id "$PROJECT_ID" --all
~~~

Find `labnet-sub` and `private-sub`.

## Task 3. Describe the subnets

~~~bash
export LAB_SUBNET='<labnet-sub-id>'
export PRIVATE_SUBNET='<private-sub-id>'

nebius --profile "$PROFILE" vpc subnet get --id "$LAB_SUBNET"
nebius --profile "$PROFILE" vpc subnet get --id "$PRIVATE_SUBNET"
~~~

Check that each `network_id` matches the table.

## Task 4. Allow ICMP and SSH in the first security group

~~~bash
nebius --profile "$PROFILE" vpc security-group list --parent-id "$PROJECT_ID" --all
~~~

Find `labnet-sg` and `privatenet-sg`. Copy their group IDs.

~~~bash
export LAB_GROUP='<labnet-sg-id>'
export PRIVATE_GROUP='<privatenet-sg-id>'

nebius --profile "$PROFILE" vpc security-rule create \
  --parent-id "$LAB_GROUP" --name allow-icmp \
  --access allow --protocol icmp --ingress-source-cidrs "$CLIENT_CIDR"

nebius --profile "$PROFILE" vpc security-rule create \
  --parent-id "$LAB_GROUP" --name allow-ssh \
  --access allow --protocol tcp --ingress-source-cidrs "$CLIENT_CIDR" \
  --ingress-destination-ports 22
~~~

Copy the IDs of the two new rules for cleanup.

## Task 5. Read back the rules

~~~bash
nebius --profile "$PROFILE" vpc security-rule list --parent-id "$LAB_GROUP" --all
~~~

Find both `ALLOW` rules. One matches ICMP. The other matches TCP port 22.

## Task 6. Deny the same traffic in the second security group

~~~bash
nebius --profile "$PROFILE" vpc security-rule create \
  --parent-id "$PRIVATE_GROUP" --name deny-icmp \
  --access deny --protocol icmp --ingress-source-cidrs "$CLIENT_CIDR"

nebius --profile "$PROFILE" vpc security-rule create \
  --parent-id "$PRIVATE_GROUP" --name deny-ssh \
  --access deny --protocol tcp --ingress-source-cidrs "$CLIENT_CIDR" \
  --ingress-destination-ports 22
~~~

Copy both deny rule IDs. List the rules and check their actions.

~~~bash
nebius --profile "$PROFILE" vpc security-rule list --parent-id "$PRIVATE_GROUP" --all
~~~

## Task 7. Find the public IPs

~~~bash
nebius --profile "$PROFILE" compute instance list --parent-id "$PROJECT_ID" --all
~~~

Copy the public IPs of `lnet-vm` and `pnet-vm` without their `/32` suffixes.

## Task 8. Ping both VMs

Run both commands from the same lab terminal.

~~~bash
ping -c 3 '<lnet-vm-public-ip>'
ping -c 3 '<pnet-vm-public-ip>'
~~~

`lnet-vm` replies. `pnet-vm` times out.

## End the lab

Use the four rule IDs you copied to clean up.

~~~bash
nebius --profile "$PROFILE" vpc security-rule delete --id '<allow-icmp-rule-id>'
nebius --profile "$PROFILE" vpc security-rule delete --id '<allow-ssh-rule-id>'
nebius --profile "$PROFILE" vpc security-rule delete --id '<deny-icmp-rule-id>'
nebius --profile "$PROFILE" vpc security-rule delete --id '<deny-ssh-rule-id>'
~~~
