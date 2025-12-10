# 1.
`cd /etc/ansible/roles/`

`sudo git clone --branch v4.14.1 https://github.com/wazuh/wazuh-ansible.git`

# 2.
Configure: /etc/ansible/roles/wazuh-ansible/playbooks/wazuh-agent.yml (hosts, manager address)

Create inventory.yml here.
### inventory.yml

```yaml
all:
  hosts:
    node-1:
      ansible_host: 172.31.80.11
      ansible_ssh_private_key_file: /home/ubuntu/.ssh/iac_key
      ansible_ssh_user: ubuntu
```
# 3.
`ansible-playbook wazuh-agent.yml -i inventory.yml`