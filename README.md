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

## ACL
Regole:
- Password: ognuno modifica la propria (+ admin, + it perché può modificare people)
- Computers: solo it (e admin) può modificare
- People: it può modificare
- Gruppo production: può leggere solo la propria entry e sottoalbero
- Altri gruppi: it modifica, production non vede
- Tutto il resto (base DN, ecc.): admin tutto, it scrive, production non legge

applicare le regole
sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f acl.ldif

## Cambio password
ldappasswd -x -D "cn=admin,dc=local,dc=lab,dc=com" -W -S "uid=mic,ou=People,dc=local,dc=lab,dc=com"
