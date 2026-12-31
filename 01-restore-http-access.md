# Restore HTTP access to a VM

| Setup | Supplied |
|---|---|
| Resources | An Ubuntu VM called `cli-web` with a public IP, an SSH key, and one attached security group |
| Access | SSH and outbound package downloads work. The group has no rule allowing inbound TCP 80. |
| Cost | The supplied VM runs in a training project. [Nebius pricing](https://nebius.com/prices) |

## Task 1. Connect to the VM and install nginx

Use your training profile and project.

~~~bash
export PROFILE='<training-profile>'
export PROJECT_ID='<project-id>'

nebius --profile "$PROFILE" iam whoami
nebius --profile "$PROFILE" compute instance list --parent-id "$PROJECT_ID" --all
~~~

Find `cli-web`. Copy its ID. Read its public IP and the ID of its attached security group.

~~~bash
export VM_ID='<cli-web-id>'
nebius --profile "$PROFILE" compute instance get --id "$VM_ID"
~~~

Copy the public IP without the `/32` suffix. Use the username and private key supplied with the VM.

~~~bash
export VM_IP='<public-ip>'
export SSH_USER='<username>'
export SSH_KEY='<private-key-path>'
ssh -i "$SSH_KEY" "$SSH_USER@$VM_IP"
~~~

Run these commands in the VM.

~~~bash
sudo apt update
sudo apt install -y nginx
curl -fsS http://localhost/
exit
~~~

The request inside the VM returns the nginx page.

## Task 2. Open port 80 and repeat the request

Copy the security group ID from the VM output and the client IPv4 CIDR from your lab setup.

~~~bash
export GROUP_ID='<attached-security-group-id>'
export CLIENT_CIDR='<lab-client-ip/32>'

nebius --profile "$PROFILE" vpc security-rule list --parent-id "$GROUP_ID" --all
~~~

Try to open the nginx page from your workstation. Expect the connection to time out.

~~~bash
curl --connect-timeout 5 "http://$VM_IP/"
~~~

Add a rule for TCP 80. Copy the new rule's ID for cleanup.

~~~bash
nebius --profile "$PROFILE" vpc security-rule create \
  --parent-id "$GROUP_ID" --name allow-http \
  --access allow --protocol tcp \
  --ingress-source-cidrs "$CLIENT_CIDR" --ingress-destination-ports 80
~~~

Run the same request again.

~~~bash
curl --connect-timeout 5 "http://$VM_IP/"
~~~

Check that the response contains the nginx welcome page.

## Task 3. Read the web server log

~~~bash
ssh -i "$SSH_KEY" "$SSH_USER@$VM_IP" 'sudo tail -n 5 /var/log/nginx/access.log'
~~~

Find the external request for `/` and its `200` status.

## End the lab

Delete the rule you created and run the request one last time.

~~~bash
export RULE_ID='<allow-http-rule-id>'
nebius --profile "$PROFILE" vpc security-rule delete --id "$RULE_ID"
curl --connect-timeout 5 "http://$VM_IP/"
~~~

The external request again times out.
