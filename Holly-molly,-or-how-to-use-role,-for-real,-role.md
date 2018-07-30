First of all, if you run playbook on machine, where you have already created user with 1000 UID, then you should also have to have ssh key generated for that user. If not, do it. 

If you do not have such user then role do it for you. Jenkins user will be created. 

Fill ./defaults/main.yml with appropriate vars if needed. 

When role finished it will output two important values: 
1. Public key of the user with 1000 UID whatever it was created or existed
2. Secret password for initialisation Jenkins in UI. 

Copy and paste these values to approptiate fields. 

You can distribute public key with that role: https://github.com/diboanches/ansible-role-user-management
Just do something like: 

  `- { role: ansible-role-user-management, vars: { name: jenkins, ssh_public_key: "{{ jenkins_key }}" } }`
