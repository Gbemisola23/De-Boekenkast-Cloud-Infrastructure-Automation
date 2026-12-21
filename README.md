# De Boekenkast – Cloud Infrastructure & Automation

## 1. Project Overview

De Boekenkast was a practical project completed as part of my Cloud Engineering training at Bit Academy.

The project involved exploring cloud infrastructure, virtual machine monitoring, Linux server administration and infrastructure automation.

I worked with Microsoft Azure and Ansible to develop practical experience in managing infrastructure and automating web server configuration.

### Technologies Used
- Microsoft Azure
- Ubuntu Server 22.04 LTS
- Ansible
- YAML
- Nginx
- Linux

---

## 2. Stage One: Azure Virtual Machine Configuration & Monitoring

The first part of the project focused on the cloud infrastructure supporting De Boekenkast.

I worked with an Azure virtual machine with the following configuration:

| Configuration | Details |
|---|---|
| VM Name | De-Boekenkast-VM |
| VM Size | Standard_B4ms |
| Operating System | Ubuntu Server 22.04 LTS |
| Region | West Europe |
| CPU | 4 vCPUs |
| Memory | 16 GiB |
| Resource Group | rg-boekenkast-prod |

### Monitoring and Performance

I examined the VM monitoring dashboard to understand its capacity and availability.

The dashboard displayed:
- Incoming traffic of 207 requests per second.
- Estimated VM capacity of approximately 170 requests per second.
- An error rate of 53.1%.
- A web service availability warning.

This highlighted the importance of monitoring infrastructure performance and understanding the relationship between resource capacity, incoming traffic and service availability.

**Evidence:** Azure VM monitoring dashboard screenshot.

---

## 3. Stage Two: Linux Web Server Configuration with Ansible

The next part of the practical work focused on configuration management and automation.

I created an Ansible playbook called `webserver.yml` to automate the configuration of an Nginx web server.

### Tasks Automated

The playbook included the following tasks:

1. Install the Nginx web server.
2. Ensure the Nginx service is running.
3. Configure the service to start automatically.
4. Deploy a custom HTML welcome page.
5. Set the file permissions to `0644`.

### Playbook Execution

I executed the playbook using:

`ansible-playbook -i inventory.ini webserver.yml`

### Execution Results

The terminal output showed:

- 4 successful tasks.
- 0 failed tasks.
- 0 unreachable hosts.

This demonstrated that the playbook executed successfully in the environment shown in the exercise.

**Evidence:** Ansible playbook and terminal execution screenshot.

---

## 4. Key Technical Skills Developed

Through these practical exercises, I gained experience with:

- Microsoft Azure virtual machines.
- Ubuntu Linux administration.
- Infrastructure monitoring.
- Understanding VM capacity and performance.
- Ansible playbook development.
- YAML configuration.
- Nginx installation and service management.
- Automated web server configuration.

---

## 5. Key Learning Outcomes

This project helped me understand how cloud infrastructure, server administration and automation contribute to managing reliable IT environments.

I also gained a better understanding of why infrastructure monitoring is important and how automation tools such as Ansible can reduce repetitive manual configuration tasks.

---

## 6. Project Evidence

The repository includes screenshots and supporting documentation demonstrating the practical exercises.

- Azure virtual machine monitoring.
- Ansible playbook configuration.
- Successful playbook execution.

---

## 7. Training Context

Completed as part of my Bit Academy Cloud Engineering programme, with an AI specialisation.
