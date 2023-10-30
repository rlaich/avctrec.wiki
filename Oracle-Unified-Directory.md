## Purpose

To support Lenovo issue investigation

### Environment: 
  - OS: Ubuntu server 22.04 (Desktop installed)
  - Oracle Unified Directory: 12.2.1.4.0
  - Java : Oracle 1.8.0_371

### Install
  - command
  - Note: can't install when logined user is root.
  ```
  java -jar fmw_12.2.1.4.0_oud.jar
  ```

### Setup LDAP server instance
  - command (setup by GUI)
  - Note
    - when use not root user to setup, default port of LDAP can't be assigned.
    - Using sudo to run setup can assign default LDAP port
    - Setup support import tree by ldif file
      - [ldap_dump-openldap.ldif](uploads/626f52350f35a1dc9998885c09c026b2/ldap_dump-openldap.ldif)(equal to ldap_dump-opensuse.ldif in example png file)
  ```
  # Enter installed OUD folder
  cd /home/$username/Oracle/Middleware/Oracle_Home/oud
  # Run Setup 
  sudo ./oud-setup
  
  ```
![oud_setup_6](uploads/87db8035f6c5316eb10f4bc510533dde/oud_setup_6.PNG)

### Test connection example
  ```
  # Admin account can Read/Search all entries
  ldapsearch -h $oud_ip -p 389 -D "cn=Manager" -w Password1 -b "dc=imm,dc=avct,dc=com" "(objectclass=*)"

  # Other LDAP user only can access entries that set proper access control value (ACI)
  # Set ACI of entry
  ldapadd -c -D "cn=Manager" -w Password1 -H ldap://10.162.246.219 -a -f aci_add.ldif

  # Test after set aci of entries
  ldapsearch -h $oud_ip -p 389 -D "uid=hurdle,ou=user,ou=login,dc=imm,dc=avct,dc=com" -w Password1 -b "dc=imm,dc=avct,dc=com" "(objectclass=*)"

  ```

### Manage LDAP server after reboot
  - command
  ```
  # Start
  # asinst_n, n is installed instance index
  cd /home/svteam/Oracle/Middleware/Oracle_Home/asinst_1/OUD/bin
  ./start-ds
  # stop
  ./stop-ds
  # Server status
  ./status
  ```

### Reference
- [Installing Oracle Unified Directory](https://docs.oracle.com/en/middleware/idm/unified-directory/12.2.1.4/oudig/lof.html#List-of-Figures)
- [Administering Oracle Unified Directory](https://docs.oracle.com/en/middleware/idm/unified-directory/12.2.1.4/oudag/index.html#Oracle%C2%AE-Fusion-Middleware)
- [Oracle Unified Directory Access Control Model](https://docs.oracle.com/cd/E52734_01/oud/OUDAG/access_control_model.htm#OUDAG00053)
- [Managing access control instructions](https://access.redhat.com/documentation/zh-tw/red_hat_directory_server/12/html/securing_red_hat_directory_server/assembly_managing-access-control-instructions_securing-rhds)
- [View aci attribute](https://docs.oracle.com/cd/E19424-01/820-4809/gadfz/index.html)
  