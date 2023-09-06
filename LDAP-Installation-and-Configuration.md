Make an host entry on each machine in /etc/hosts for name resolution.

192.168.1.10 master.ashish.in server
192.168.1.20 node.ashish.in client


1. Install the required LDAP Packages "Openldap":

[root@linux1 ~]# yum -y install openldap compat-openldap openldap-clients openldap-servers openldap-servers-sql openldap-devel

systemctl start slapd
systemctl enable slapd



2. Create a LDAP root passwd for administration purpose.
[root@linux1 ~]# slappasswd
New password:sl
Re-enter new password: (Enter password)
{SSHA}bMqsRzkwEigWrBVB0VT+woS23zl5XuW5


3. Edit OpenLDAP Server Configuration

# vi db.ldif

-------------------------------------------
dn: olcDatabase={2}hdb,cn=config
changetype: modify
replace: olcSuffix
olcSuffix: dc=ashish,dc=in

dn: olcDatabase={2}hdb,cn=config
changetype: modify
replace: olcRootDN
olcRootDN: cn=Manager,dc=ashish,dc=in

dn: olcDatabase={2}hdb,cn=config
changetype: modify
replace: olcRootPW
olcRootPW: {SSHA} X/NrYYabI0CLHbDeLkngTXkzMLB7oZvL
-------------------------------------------

# ldapmodify -Y EXTERNAL  -H ldapi:/// -f db.ldif

# vi monitor.ldif

-------------------------------------------
dn: olcDatabase={1}monitor,cn=config
changetype: modify
replace: olcAccess
olcAccess: {0}to * by dn.base="gidNumber=0+uidNumber=0,cn=peercred,cn=external, cn=auth" read by dn.base="cn=manager,dc=ashish,dc=in" read by * none
-------------------------------------------

# ldapmodify -Y EXTERNAL  -H ldapi:/// -f monitor.ldif

Verify the configuration

[root@linux1 cn=config]# slaptest -u
56abba86 ldif_read_file: checksum error on "/etc/openldap/slapd.d/cn=config/olcDatabase={1}monitor.ldif"
56abba86 ldif_read_file: checksum error on "/etc/openldap/slapd.d/cn=config/olcDatabase={2}hdb.ldif"
config file testing succeeded

Ignore the Checksum errors as of now.

Copy the sample database configuration file to /var/lib/ldap and update the file permissions.

# cp /usr/share/openldap-servers/DB_CONFIG.example /var/lib/ldap/DB_CONFIG
# chown ldap:ldap /var/lib/ldap/*


Add the following LDAP Schemas

# ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/cosine.ldif
# ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/nis.ldif
# ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/inetorgperson.ldif
# ldapadd -Y EXTERNAL -H ldapi:/// -f attribute.ldif

# vi attribute.ldif   
=============================================================


9. Generate a base.ldif file for your Domain

# vi /root/base.ldif
Copy the below lines and paste inside the file /root/base.ldif.
-------------------------------------------
dn: dc=ashish,dc=in
dc: ashish
objectClass: top
objectClass: domain

dn: cn=Manager ,dc=ashish,dc=in
objectClass: organizationalRole
cn: Manager
description: LDAP Manager

dn: ou=People,dc=ashish,dc=in
objectClass: organizationalUnit
ou: People

dn: ou=Group,dc=ashish,dc=in
objectClass: organizationalUnit
ou: Group
-------------------------------------------
ldapadd -x -W -D "cn=Manager,dc=ashish,dc=in" -f base.ldif

Install Migration tool :
wget https://rpmfind.net/linux/centos/7.9.2009/os/x86_64/Packages/migrationtools-47-15.el7.noarch.rpm
rpm -ivh migrationtools-47-15.el7.noarch.rpm
# ll /usr/share/migrationtools/
cd /usr/share/migrationtools/
vi migrate_common.ph    <<<<<<<<<  change dc name

# vi file
displayName:test1
username:test1
email:test1@cdac.in
organization:People
mobile:863882486
gender:Male
institute:Tezpur University
department:Electronics and Communication Engineering
designation:PHD-Student
domain:AI/ML/DL
subdomain:Healthcare
application:NA
projectname:ECG Abnormality Classification on An Ultra Low Power Microcontroller
pi:Prof Soumik Roy
amount:NA
funded:free
cpuhours:0
gpuhours:0
startdate(dd-mm-yyyy):01-06-2023
enddate(dd-mm-yyyy):NA
address:M V College111
description:Development of Machine Learning models along with clinical validation for early detection of cardiovascular disease in real time

vi useradd.sh    >>>>>>>>> add from folder and change the IP in file add master IP
Vi userdel.sh   >>>>>>>> add content from folder

12. Test the configuration.
# ldapsearch -x cn=test -b dc=ashish,dc=in

To delete an entry from LDAP:

userdel.sh
----------------------------------------------------------------------------------------------
read -p "Enter name" name
ldapdelete -x  -w "Pass"  -D 'cn=Manager,dc=ashish,dc=in' "uid=$name,ou=HPC,dc=ashish,dc=in"
ldapdelete -x  -w "Pass" -D 'cn=Manager,dc=ashish,dc=in' "cn=$name,ou=Group,dc=ashish,dc=in"
----------------------------------------------------------------------------------------------


OpenLDAP Client end configuration:


# yum install -y openldap-clients nss-pam-ldapd

# yum --installroot=/install/netboot/centos7.9/x86_64/cpu/rootimg install -y openldap-clients nss-pam-ldapd authconfig

# packimage  centos7.9-x86_64-netboot-cpu

# nodeset compute osimage=centos7.9-x86_64-netboot-cpu

# authconfig --enableldap --enableldapauth --ldapserver=10.10.10.1 --ldapbasedn="dc=cdac,dc=in" --enablemkhomedir --update

# systemctl restart  nslcd

# getent passwd

#ldapsearch -x

---------------------------------------------------------------------------------------------------------------
vi /etc/pam.d/password-auth-ac    >> edit file and replace pam_sss.so to pam_ldap.so entry in this


vi /etc/nsswitch.conf    <<<<<<<<< add ldap in this file like below

passwd:     files sss ldap
shadow:     files sss ldap
group:      files sss ldap
---------------------------------------------------------------------------------------------------------------


add user:

add user details in /root/users.ldif file

ldapadd -x -W -D "cn=manager,dc=ashish,dc=in" -f users.ldif

add new password for user:

ldappasswd -x -W -D "cn=Manager,dc=cdac,dc=in" -S  uid=ldapuser3,ou=People,dc=ashish,dc=in

Reset password for user:

ldappasswd -x -W -D "cn=Manager,dc=cdac,dc=in"  uid=ldapuser3,ou=People,dc=ashish,dc=in

===========================

data path:    /var/lib/ldap/
Configuration Path:    /etc/openldap/slapd.d/cn\=config/


