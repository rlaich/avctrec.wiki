To solve issue of "Follow-up questions on AD - Lenovo XC" issue.

It is required to Setup a Forest/Cross Domain AD server like the data which provided by Lenovo.

Setup steps

**A. Setup Forest Server**
1. Install 1st Windows Server 2012 or later(here is 2016)
2. In Server Manager>Add Roles and Features
3. At Server Roles, select Active Directory Domain Service and DNS Server
4. After check information run install
5. After Install, Task icon of Server Manager will show to promote
6. Select Add a new forest, and give dvadmin.travt.net for Root Domain name.
7. Finish Setup AD server.

**B. Setup Tree Server**
1. Install 2nd Windows Server 2012 or later(here is 2016)
2. Set DNS server of 2nd Server, point to Server 1(Here is 10.162.246.66), 
    - DNS server 1: **127.0.0.1**
    - DNS server 2: **10.162.246.66**
3. Set DNS server of 1st Server, point to Server 2(Here is 10.162.245.186)    
    - DNS server 1: **127.0.0.1**
    - DNS server 2: **10.162.245.186**
4. In Server Manager>Add Roles and Features
5. At Server Roles, select Active Directory Domain Service and DNS Server
6. After check information run install
7. After Install, Task icon of Server Manager will show to promote
8. Select "Add a new domain to an existing forest", give informations:
   - Domain Type: **Tree Domain**
   - Forest name: **dvadmin.travt.net**
   - New Domain name: **dvprod.travt.net**
   - Credential: **dvadmin\administrator** with password Password1
9. Finish Setup AD server.

**C. Configure server**
1. Open Microsoft Management Console
    - run mmc
2. Add required Snap-in, File> Add/Remove Snamp-in...
    - Active Directory Users and Computers
    - DNS
    - Group policy Management
3. Run Delegate Control... to add Administrator of Server 2 (dvprod.travt.net), make it allow to set user in Server 2 into Group in Server 1.
    - Active Directory Users and Computers> Users>mouse right button>Delegate Control...
4. Delegation of Control Wizard, step 2
    - Select Add, 
      - Locations: "dvprod.travt.net"
      - object name: Administrator
5. Step 3
    - Select all check box of Delegate the following common tasks:
6. Finish Delegation of Control Wizard
7. In server 1(dvadmin.travt.net), create a user admin and an Universal Group named sdc
8. In server 2(dvprod.travt.net), create a user faye and assign MemberOf to Group sdc in dvadmin.travt.net

**D. Others**
1. Ref to SV team sharepoint wiki to finish settings
   - https://vertivco.sharepoint.com/teams/engineering/firmware/aess/PE/TeamSV/SV%20Wiki/LDAP.aspx
2. Ref to Hurdle test LDAP - AD LDAP server test cases to set configuration in BMC, then test connection via LDAP.

[NOTE]
1. Can't using copy VM to add Tree domain to Forest, because the SID is the same, it will be check as exist.
2. Setup C>2 and C>3 is important, to allow server 1 and server 2 can communicate each other as expected.
3. The format of Credential should be **domain\administrator**, domain\Administrator can't be used in my experience 
4. User password updated @2021/10/29, Password3 for Windows Server 2016 -1, Password4 for Windows Server 2016 -2

Reference: 
1. Setup AD on Windows Server 2016
  - http://pc-addicts.com/setup-active-directory-server-2016/

2. Setup Cross Domain
  - https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-a-new-windows-server-2012-active-directory-child-or-tree-domain--level-200-

3. Trouble shooting
  - https://social.technet.microsoft.com/Forums/en-US/6fd4e51a-e275-49b9-91a5-57f281a02cc7/