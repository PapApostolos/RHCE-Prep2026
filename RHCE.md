
# Introcutory concepts

## Podman
.devcontainer:
 -  "image": "ghcr.io/ansible/community-ansible-dev-tools:latest",

podman images:
- localhost/apap/ibm/ee-test1                                           v1.0
- localhost/ee-test1                                                    v1
- registry.redhat.io/ansible-automation-platform-27/ee-supported-rhel9  latest
- registry.redhat.io/ansible-automation-platform-26/ee-minimal-rhel9    latest
- ghcr.io/ansible/community-ansible-dev-tools                           latest
- registry.redhat.io/ubi8/ubi                                           latest


# MAIN

## ROLES

![alt text](image.png)

# Post

### ALIAS
alias ad="ansible-doc";
alias ac="ansible-config";
alias ai="ansible-inventory";
alias an="ansible-navigator"; alias anm="ansible-navigator -m stdout";
alias anck="ansible-navigator -m stdout --check";
alias ansck="ansible-navigator -m stdout --sytanx-check";
export ansible_config="/mnt/c/users/apostolospapatheodor/desktop/redhat/rhce/prep-win1/ansible.cfg";
export ANSIBLE_CONFIG="/mnt/c/Users/ApostolosPapatheodor/Desktop/RedHat/RHCE/RHCE-Prep2026/prep1/ansible.cfg";

# MODDELS

## Examples

Filters to create each group defined by the users variable:

```
  - name: Add required groups
    loop: "{{ users | map(attribute='groups') | flatten | unique }}"
    ansible.builtin.group:
      name: "{{ item }}"
      state: present```


 vars/users_vars.yml variable file in the root of the system-user project folder and review its contents:

```
---
users:
  - username: user1
    groups: webadmin
  - username: user2
    groups: webadmin
```
