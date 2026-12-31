# Create two VPCs with the Nebius CLI

| Setup | Supplied |
|---|---|
| Access | A fresh training project, its profile and project ID, and the client IPv4 CIDR |
| Pools | Two private pools containing `10.0.0.0/28` and `10.1.0.0/28` respectively, plus a public pool for the two networks |
| Compute | An Ubuntu image ID in the lab region and availability for the `cpu-d3`, `4vcpu-16gb` preset |
| Cost | Two CPU VMs and their boot disks. [Nebius pricing](https://nebius.com/prices) |

## Task 1. Create the first network

~~~bash
export PROFILE='<training-profile>'
export PROJECT_ID='<project-id>'
export CLIENT_CIDR='<lab-client-ip/32>'
export LAB_POOL_ID='<private-pool-with-10.0.0.0/28>'
export PRIVATE_POOL_ID='<private-pool-with-10.1.0.0/28>'
export PUBLIC_POOL_ID='<public-pool-id>'

nebius --profile "$PROFILE" vpc network create --parent-id "$PROJECT_ID" --name labnet \
  --ipv4-private-pools-pools "[{\"id\":\"$LAB_POOL_ID\"}]" \
  --ipv4-public-pools-pools "[{\"id\":\"$PUBLIC_POOL_ID\"}]"
~~~

Copy `metadata.id`. Check that the network reaches `READY`.

## Task 2. Create the first subnet

~~~bash
export LABNET_ID='<labnet-id>'

nebius --profile "$PROFILE" vpc subnet create --parent-id "$PROJECT_ID" \
  --network-id "$LABNET_ID" --name labnet-sub \
  --ipv4-private-pools-pools '[{"cidrs":[{"cidr":"10.0.0.0/28"}]}]' \
  --ipv4-public-pools-use-network-pools=true
~~~

Copy the subnet ID. Check the network ID and the `10.0.0.0/28` range in the output.

## Task 3. List and describe the networks

~~~bash
nebius --profile "$PROFILE" vpc network list --parent-id "$PROJECT_ID" --all
nebius --profile "$PROFILE" vpc network get --id "$LABNET_ID"
~~~

Find `labnet` and the private pool you assigned.

## Task 4. List the subnets

~~~bash
nebius --profile "$PROFILE" vpc subnet list --parent-id "$PROJECT_ID" --all
~~~

Find `labnet-sub` under the network ID you recorded.

## Task 5. Create the allow rules

~~~bash
nebius --profile "$PROFILE" vpc security-group create \
  --parent-id "$PROJECT_ID" --network-id "$LABNET_ID" --name labnet-sg
~~~

Copy the group ID and create one rule for each protocol.

~~~bash
export LAB_GROUP='<labnet-sg-id>'

nebius --profile "$PROFILE" vpc security-rule create --parent-id "$LAB_GROUP" \
  --name allow-icmp --access allow --protocol icmp --ingress-source-cidrs "$CLIENT_CIDR"

nebius --profile "$PROFILE" vpc security-rule create --parent-id "$LAB_GROUP" \
  --name allow-ssh --access allow --protocol tcp --ingress-source-cidrs "$CLIENT_CIDR" \
  --ingress-destination-ports 22
~~~

Copy the two rule IDs.

## Task 6. Describe a rule

~~~bash
nebius --profile "$PROFILE" vpc security-rule get --id '<allow-ssh-rule-id>'
~~~

Check that the rule allows TCP port 22 from the test client.

## Task 7. Build the second network

~~~bash
nebius --profile "$PROFILE" vpc network create --parent-id "$PROJECT_ID" --name privatenet \
  --ipv4-private-pools-pools "[{\"id\":\"$PRIVATE_POOL_ID\"}]" \
  --ipv4-public-pools-pools "[{\"id\":\"$PUBLIC_POOL_ID\"}]"
~~~

Copy the network ID and create its subnet and security group.

~~~bash
export PRIVATENET_ID='<privatenet-id>'

nebius --profile "$PROFILE" vpc subnet create --parent-id "$PROJECT_ID" \
  --network-id "$PRIVATENET_ID" --name private-sub \
  --ipv4-private-pools-pools '[{"cidrs":[{"cidr":"10.1.0.0/28"}]}]' \
  --ipv4-public-pools-use-network-pools=true

nebius --profile "$PROFILE" vpc security-group create \
  --parent-id "$PROJECT_ID" --network-id "$PRIVATENET_ID" --name privatenet-sg
~~~

Copy the subnet ID and group ID. Add the deny rules.

~~~bash
export PRIVATE_GROUP='<privatenet-sg-id>'

nebius --profile "$PROFILE" vpc security-rule create --parent-id "$PRIVATE_GROUP" \
  --name deny-icmp --access deny --protocol icmp --ingress-source-cidrs "$CLIENT_CIDR"

nebius --profile "$PROFILE" vpc security-rule create --parent-id "$PRIVATE_GROUP" \
  --name deny-ssh --access deny --protocol tcp --ingress-source-cidrs "$CLIENT_CIDR" \
  --ingress-destination-ports 22

nebius --profile "$PROFILE" vpc security-rule list --parent-id "$PRIVATE_GROUP" --all
~~~

Copy the deny rule IDs. The list shows `DENY` for both rules.

## Task 8. Create one VM in each subnet

Create `pnet-vm` with the CLI.

~~~bash
export PRIVATE_SUBNET='<private-sub-id>'
export IMAGE_ID='<ubuntu-image-id>'

nebius --profile "$PROFILE" compute instance create --parent-id "$PROJECT_ID" \
  --name pnet-vm --resources-platform cpu-d3 --resources-preset 4vcpu-16gb \
  --boot-disk-attach-mode read_write --boot-disk-managed-disk-name pnet-vm-boot \
  --boot-disk-managed-disk-type network_ssd --boot-disk-managed-disk-size-gibibytes 50 \
  --boot-disk-managed-disk-source-image-id "$IMAGE_ID" \
  --network-interfaces "[{\"name\":\"eth0\",\"subnet_id\":\"$PRIVATE_SUBNET\",\"ip_address\":{},\"public_ip_address\":{},\"security_groups\":[{\"id\":\"$PRIVATE_GROUP\"}]}]"
~~~

In the Nebius console, open **Compute → Virtual machines** and create `lnet-vm`. Use the same Ubuntu image, platform, preset and 50 GiB boot disk. Select `labnet-sub`, enable a public IPv4 address, and assign `labnet-sg` to its interface.

~~~bash
nebius --profile "$PROFILE" compute instance list --parent-id "$PROJECT_ID" --all
~~~

Check that both VMs are `RUNNING`. Copy their IDs and public IPs without `/32`.

## Task 9. Test the two public addresses

~~~bash
ping -c 3 '<lnet-vm-public-ip>'
ping -c 3 '<pnet-vm-public-ip>'
~~~

`lnet-vm` replies. `pnet-vm` times out.

## End the lab

Delete the two VMs first, then the rules, groups, subnets and networks you created.

~~~bash
nebius --profile "$PROFILE" compute instance delete --id '<lnet-vm-id>'
nebius --profile "$PROFILE" compute instance delete --id '<pnet-vm-id>'

nebius --profile "$PROFILE" vpc security-rule delete --id '<allow-icmp-rule-id>'
nebius --profile "$PROFILE" vpc security-rule delete --id '<allow-ssh-rule-id>'
nebius --profile "$PROFILE" vpc security-rule delete --id '<deny-icmp-rule-id>'
nebius --profile "$PROFILE" vpc security-rule delete --id '<deny-ssh-rule-id>'

nebius --profile "$PROFILE" vpc security-group delete --id "$LAB_GROUP"
nebius --profile "$PROFILE" vpc security-group delete --id "$PRIVATE_GROUP"
nebius --profile "$PROFILE" vpc subnet delete --id '<labnet-sub-id>'
nebius --profile "$PROFILE" vpc subnet delete --id "$PRIVATE_SUBNET"
nebius --profile "$PROFILE" vpc network delete --id "$LABNET_ID"
nebius --profile "$PROFILE" vpc network delete --id "$PRIVATENET_ID"
~~~
