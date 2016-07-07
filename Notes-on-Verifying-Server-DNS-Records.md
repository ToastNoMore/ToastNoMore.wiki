#Notes on Verifying Server DNS Records

##How to verify that SRV DNS records have been created for a domain controller
https://support.microsoft.com/en-gb/kb/816587  
  
To use Nslookup to verify the SRV records, follow these steps:  
    1. On your DNS, click Start, and then click Run.  
    2. In the Open box, type cmd.  
    3. Type nslookup, and then press ENTER.  
    4. Type set type=all, and then press ENTER.  
    5. Type _ldap._tcp.dc._msdcs.Domain_Name, where Domain_Name is the name of your domain, and then press ENTER.  