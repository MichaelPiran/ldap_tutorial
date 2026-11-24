# ldap_tutorial

## ldap client
LEX
https://www.ldapexplorer.com/index.htm

# install ldap
sudo apt install slapd ldap-utils

## add config
ldapadd -x -D "cn=admin,dc=local,dc=lab,dc=com" -W -f add_content.ldif

## search node
ldapsearch -x -b "dc=local,dc=lab,dc=com" dn

## delete node
ldapdelete -x -D "cn=admin,dc=local,dc=lab,dc=com" -W -r "ou=Groups,dc=local,dc=lab,dc=com"

## Ldap structure
LOCAL
- GROUPS
  - it
  - production
- PEOPLE
  - mic
    g: it
  - pippo
    g: it
  - pluto
    g: production
- COMPUTERS
  - pc-001
    o: mic
  - pc-002
    o: pippo
  - pc003
    0: pluto
