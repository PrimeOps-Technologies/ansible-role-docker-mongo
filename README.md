# 🚀 Ansible Role — Nginx + PHP 7.4

[![PrimeOps-Technologies](https://img.shields.io/badge/Made%20By-PrimeOps-blue?style=flat-square&logo=ansible)](https://primeops.co.in)
[![Ansible](https://img.shields.io/badge/Ansible-2.9%2B-green.svg?logo=ansible)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg)](LICENSE)

This Ansible role is designed to manage mongo databases and users on Ubuntu.

---

## 🏢 About PrimeOps-Technologies

**PrimeOps-Technologies** delivers **Cloud & DevOps excellence** for modern teams:
- 🚀 **Infrastructure Automation** with Terraform, Ansible & Kubernetes
- 💰 **Cost Optimization** via scaling & right-sizing
- 🛡️ **Security & Compliance** baked into CI/CD pipelines
- ⚙️ **Fully Managed Operations** across AWS, Azure, and GCP


> 💡 Need enterprise-grade DevOps automation?
> 👉 Visit [**primeops.co.in**](https://primeops.co.in) or email **primeopstechnologies@gmail.com**

---

## Table of Contents
- [Example Playbook](#Example-Playbook)
- [Role Variables](#Role-Variables)
- [License](#license)


## Example Playbook


```yaml
- hosts: localhost
  remote_user: root
  become: true
  roles:
    - PrimeOps-Technologies.ansible_role_mongo
```

## Role Variables

You can customize the role behavior by modifying the following variables:
- `MONGO_INITDB_ROOT_PASSWORD`: The root password for mongo.
- `MONGODB_DATABASE`: A list of databases to create.
- `MONGODB_USER`: A list of users to create.

Example of variables in `defaults/main.yml`:

```yaml

mongodb_version: "latest"
mongodb_cluster_name: mongo
mongodb_bind_ip: 0.0.0.0
mongodb_bind_port: 27017

mongodb_user: mongodb
mongodb_group: mongodb

mount_path: "/data"
mongodb_opt_dir: "/opt/{{ mongodb_cluster_name }}"
mongodb_data_dir: "{{ mount_path }}/{{ mongodb_cluster_name }}"

MONGO_INITDB_DATABASE: test
MONGO_INITDB_ROOT_PASSWORD: LzSpJLgoGbQjwJC
MONGODB_USER: app
MONGODB_PASSWORD: 1234
MONGODB_DATABASE: test


```

## 🖥️ Supported Platforms

| OS | Versions |
|----|----------|
| **Ubuntu** | 18.04, 20.04, 22.04 |
| **Debian** | 10, 11 |

## 👥 Team Members
<table> <tr> <td align="center"> <img src="https://github.com/yrahul05.png" width="80" style="border-radius:50%"><br> <strong>Rahul Yadav</strong><br> <sub>CEO & CTO</sub><br> <a href="https://github.com/yrahul05">@yrahul05</a> </td>  <td align="center"> <img src="https://github.com/themanojkumawat.png" width="80" style="border-radius:50%"><br> <strong>Manoj Kumawat</strong><br> <sub>DevOps Lead</sub><br> <a href="https://github.com/themanojkumawat">@themanojkumawat</a> </td> <td align="center"> <img src="https://github.com/sureshyadav76.png" width="80" style="border-radius:50%"><br> <strong>Suresh Yadav</strong><br> <sub>Senior DevOps Engineer</sub><br> <a href="https://github.com/sureshyadav76">@sureshyadav76</a> </td> <td align="center"> <img src="https://github.com/therahul28.png" width="80" style="border-radius:50%"><br> <strong>Rahul</strong><br> <sub>Senior DevOps Engineer</sub><br> <a href="https://github.com/therahul28">@therahul28</a> </td> <td align="center"> <img src="https://github.com/abhisharma24.png" width="80" style="border-radius:50%"><br> <strong>Abhi Sharma</strong><br> <sub>Senior DevOps Engineer</sub><br> <a href="https://github.com/abhisharma24">@abhisharma24</a> </td> <td align="center"> <img src="https://github.com/Rohityadav-7.png" width="80" style="border-radius:50%"><br> <strong>Rohit Yadav</strong><br> <sub>COO</sub><br> <a href="https://github.com/Rohityadav-7">@Rohityadav-7</a> </td>  </tr> </table>


### 💙 Maintained by [PrimeOps-Technologies](https://primeops.co.in)
> PrimeOps-Technologies — Simplifying Cloud, Securing Scale.