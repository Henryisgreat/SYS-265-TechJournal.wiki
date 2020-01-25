ADD PORT TO FIREWALL
`firewall-cmd --zone=public --add-port8008/tcp --permanent`

RELOAD FIREWALL
`firewall-cmd --reload`