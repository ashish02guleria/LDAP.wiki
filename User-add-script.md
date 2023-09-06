#!/bin/bash
while IFS= read -r line; do
        line=$(echo $line | sed 's/^\s+//g' )
        #line=$(echo $line |  sed 's/^[ ]\+//g')
        #line=$(echo $line | xargs )
        #line=$(echo $line | sed 's/^[ \s]*//')
        a="$a $line^"
done < "file"
echo $a
#-------------------------------------------------------------
value=$(cat file | wc -l)
if [[ $value -lt 20 ]];then
echo "%$%$%$%$---All Fields are neccessary---$%$%$%$"
exit 1
fi
#--------------------------------------------------------------
displayName=$(echo $a | awk -F '[:^]' '{print $2}');name=$(echo $a | awk -F '[:^]' '{print $4}')
em=$(echo $a | awk -F '[:^]' '{print $6}');organization=$(echo $a | awk -F '[:^]' '{print $8}')
mobile=$(echo $a | awk -F '[:^]' '{print $10}');gender=$(echo $a | awk -F '[:^]' '{print $12}')
institute=$(echo $a | awk -F '[:^]' '{print $14}');department=$(echo $a | awk -F '[:^]' '{print $16}')
designation=$(echo $a | awk -F '[:^]' '{print $18}');domain=$(echo $a | awk -F '[:^]' '{print $20}')
subdomain=$(echo $a | awk -F '[:^]' '{print $22}');application=$(echo $a | awk -F '[:^]' '{print $24}')
projectname=$(echo $a | awk -F '[:^]' '{print $26}');
pi=$(echo $a | awk -F '[:^]' '{print $28}');amount=$(echo $a | awk -F '[:^]' '{print $30}')
funded=$(echo $a | awk -F '[:^]' '{print $32}');cpuhours=$(echo $a | awk -F '[:^]' '{print $34}')
gpuhours=$(echo $a | awk -F '[:^]' '{print $36}');startdate=$(echo $a | awk -F '[:^]' '{print $38}')
enddate=$(echo $a | awk -F '[:^]' '{print $40}');address=$(echo $a | awk -F '[:^]' '{print $42}')
description=$(echo $a | awk -F '[:^]' '{print $44}');

#----------------------------------------------------------------------------------------
dc=$(ldapsearch -x dc=* | grep dn: | head -n 1 | cut -d : -f2 | sed 's/^ *//g')
echo $dc
#------------------------------------------------------------------------------------------------
useradd $name
#--------------------------------------- Adding passowrd ------------------------------------------
echo "$name@@321" | passwd $name --stdin
echo "User password is $name@@321"
#---------------------------------------- Creating Local User ----------------------------------------
grep -w "^$name" /etc/passwd > /tmp/passwd
grep -w "^$name" /etc/group > /tmp/group
#---------------------------------------- Crating Ldif file ------------------------------------------
cd /usr/share/migrationtools
./migrate_passwd.pl /tmp/passwd /tmp/users.ldif
./migrate_group.pl /tmp/group /tmp/groups.ldif
sed -i "/mail:/s/.*/mail: $em/; s/ou=People/ou=$organization/g; /^$/d" /tmp/users.ldif
echo """ObjectClass: ExtensibleObject
displayName: $displayName
mobile: $mobile
gender: $gender
institute: $institute
department: $department
designation: $designation
application: $application
projectname: $projectname
PI-HOD: $pi
domain: $domain
subdomain: $subdomain
amount: $amount
funded: $funded
cpuhours: $cpuhours
gpuhours: $gpuhours
startdate: $startdate
enddate: $enddate
address: $address
description: $description""" >> /tmp/users.ldif

read -sp "Enter the Ldap Server Password :" pass
exitstatus=$?
if [[ $exitstatus == 0 ]]; then
    ldapadd -x -h 10.10.10.1 -w "$pass" -D "cn=Manager,$dc" -f /tmp/users.ldif > /dev/null 2>&1
        if [[ $(echo $?) -eq 49 ]];then
                read -ep "Enter the valid LDAP password: " pass
                ldapadd -x -h 10.10.10.1 -w "$pass" -D "cn=Manager,$dc"  -f /tmp/users.ldif > /dev/null 2>&1
        fi
        ldapadd -x -h 10.10.10.1 -w "$pass" -D "cn=Manager,$dc" -f /tmp/groups.ldif > /dev/null 2>&1
        if [[ $(echo $?) -eq 49 ]];then
        echo "find out valid password of ldap Server"
        exit 1
        else
                echo "user created successfully . . ."
        fi
else
        echo "User selected Cancel."
        exit 0
fi

su - $name<<'EOF'
mkdir -m700 .ssh
cd .ssh
ssh-keygen -t rsa -N "" -f id_rsa
cat id_rsa.pub > authorized_keys
chmod 600 authorized_keys
cat > config <<'HI'
Host *
StrictHostKeyChecking no
HI
chmod 600 config
EOF

