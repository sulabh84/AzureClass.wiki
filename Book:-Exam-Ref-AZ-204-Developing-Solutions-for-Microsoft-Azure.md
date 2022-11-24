## Reference
```
Book: [Exam Ref AZ-204 Developing Solutions for Microsoft Azure](https://learning.oreilly.com/library/view/exam-ref-az-204/9780136798255/)
Author: Santiago Fernández Muñoz
```

## Virtual Machines
* Azure do not provide OS upgrade in VM, it needs to create new VM and migrate properties
* VM Creation need below properties:
```
   Name
   Location
   Size
   Limits: By default, each subscription has a limit of 20 VMs per region
   Extensions: Extensions enable you to automate some tasks or configuration once the deployment of your VM completes successfully
   Related resources: public ip, which traffic to go in and out
     Resource group, 
     Storage account, 
     Virtual network, 
     Network interface
```

  
```