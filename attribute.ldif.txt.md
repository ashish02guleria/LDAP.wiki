dn: cn=nsmattribute,cn=schema,cn=config
objectClass: olcSchemaConfig
cn: nsmattribute
olcAttributeTypes: {0}( 1.3.6.1.4.1.42.2.27.4.1.6.6 NAME 'application' DESC
 'application' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15
 SINGLE-VALUE )
olcAttributeTypes: {1}( 1.3.6.1.4.1.42.2.27.4.1.6.7 NAME 'domain' DESC 'user
  domain' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15 SINGL
 E-VALUE )
olcAttributeTypes: {2}( 1.3.6.1.4.1.42.2.27.4.1.6.8 NAME 'subdomain' DESC 'u
 ser subdomain' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15
  SINGLE-VALUE )
olcAttributeTypes: {3}( 1.3.6.1.4.1.42.2.27.4.1.6.9 NAME 'designation' DESC
 'user designation' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.
 1.15 SINGLE-VALUE )
olcAttributeTypes: {4}( 1.3.6.1.4.1.42.2.27.4.1.6.10 NAME 'funded' DESC 'Ent
 er value like free, nsm, personal, commercial' EQUALITY caseIgnoreMatch SYNT
 AX 1.3.6.1.4.1.1466.115.121.1.15 SINGLE-VALUE )
olcAttributeTypes: {5}( 1.3.6.1.4.1.42.2.27.4.1.6.11 NAME 'amount' DESC 'san
 ction amount' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15
 SINGLE-VALUE )
olcAttributeTypes: {6}( 1.3.6.1.4.1.42.2.27.4.1.6.12 NAME 'cpuhours' DESC 't
 otal cpuhours' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15
  SINGLE-VALUE )
olcAttributeTypes: {7}( 1.3.6.1.4.1.42.2.27.4.1.6.13 NAME 'gpuhours' DESC 't
 otal gpuhours' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15
  SINGLE-VALUE )
olcAttributeTypes: {8}( 1.3.6.1.4.1.42.2.27.4.1.6.14 NAME 'startdate' DESC '
 user project starting date' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466
 .115.121.1.15 SINGLE-VALUE )
olcAttributeTypes: {9}( 1.3.6.1.4.1.42.2.27.4.1.6.15 NAME 'enddate' DESC 'us
 er project ending date' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115
 .121.1.15 SINGLE-VALUE )
olcAttributeTypes: {10}( 1.3.6.1.4.1.42.2.27.4.1.6.16 NAME 'gender' DESC 'ge
 nder identity' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15
  SINGLE-VALUE )
olcAttributeTypes: {11}( 1.3.6.1.4.1.42.2.27.4.1.6.17 NAME 'department' DESC
  'user department' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.
 1.15 SINGLE-VALUE )
olcAttributeTypes: {12}( 1.3.6.1.4.1.42.2.27.4.1.6.18 NAME 'institute' DESC
 'user institute' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.
 15 SINGLE-VALUE )
olcAttributeTypes: {13}( 1.3.6.1.4.1.42.2.27.4.1.6.19 NAME 'address' DESC 'u
 ser Address' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15 S
 INGLE-VALUE )
olcAttributeTypes: {14}( 1.3.6.1.4.1.42.2.27.4.1.6.20 NAME 'PI-HOD' DESC 'u
 ser HOD Name' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15 S
 INGLE-VALUE )
olcAttributeTypes: {15}( 1.3.6.1.4.1.42.2.27.4.1.6.21 NAME 'projectname' DESC 'u
 ser project name' EQUALITY caseIgnoreMatch SYNTAX 1.3.6.1.4.1.1466.115.121.1.15 S
 INGLE-VALUE )
olcObjectClasses: ( 1.3.6.1.4.1.42.2.27.4.2.1.1
  NAME 'nsmproject'
  DESC 'nsm custom schema'
  SUP top
  STRUCTURAL
  MUST cn )