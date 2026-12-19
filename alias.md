LESS=-XF

# ALIAS
cd prep2;
export LESS='-XF';
alias a='ansible LOCAL_SERVERS'
alias ad="ansible-doc"
alias av="ansible-vault"
alias ac="ansible-config"
alias ai="ansible-inventory"
alias an="ansible-navigator"
alias anm="ansible-navigator -m stdout"
alias an_ee="ansible-navigator --eei registry.redhat.io/ansible-automation-platform-27/ee-minimal-rhel9:2.16 "

alias c=clear;
c;

# ssh rhel-apap@172.20.10.10
# ssh rhel-apap@192.168.122.195