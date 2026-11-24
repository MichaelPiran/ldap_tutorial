# ldap_tutorial

## ldap client
LEX
https://www.ldapexplorer.com/index.htm

# install ldap
sudo apt install slapd ldap-utils

## search node
ldapsearch -x -b "dc=rojlocal,dc=lab,dc=com" dn

## delete node
ldapdelete -x -D "cn=admin,dc=rojlocal,dc=lab,dc=com" -W -r "ou=Groups,dc=rojlocal,dc=lab,dc=com"

## add config
ldapadd -x -D "cn=admin,dc=rojlocal,dc=lab,dc=com" -W -f add_content.ldif
