The functions listed below use the OLE DB ADSI provider to query Active Directory for a list of domain users, computers, and other configuration information.  Each function can execute the LDAP query through a SQL Server link (OpenQuery) or AdHoc query (OpenRowset).  Use the -UseAdHoc flag to switch between modes. All functions require the sysadmin role, or the privileges to execute an ad-hoc query or create a link.

|Function Name                 |Description |Obtains Sysadmin Privs|
|:-----------------------------|:-----------|:---------|
|Get-SQLDomainAccountPolicy||Yes|
|Get-SQLDomainComputer||Yes|
|Get-SQLDomainController||Yes|
|Get-SQLDomainExploitableSystem||Yes|
|Get-SQLDomainGroup||Yes|
|Get-SQLDomainGroupMember||Yes|
|Get-SQLDomainObject||Yes|
|Get-SQLDomainOu||Yes|
|Get-SQLDomainPasswordsLAPS||Yes|
|Get-SQLDomainSite||Yes|
|Get-SQLDomainSubnet||Yes|
|Get-SQLDomainTrust||Yes|
|Get-SQLDomainUser||Yes|
|Get-SQLDomainUser -UserState ||Yes|
|Get-SQLDomainUser -UserState All||Yes|
|Get-SQLDomainUser -UserState Disabled||Yes|
|Get-SQLDomainUser -UserState Enabled||Yes|
|Get-SQLDomainUser -UserState Locked||Yes|
|Get-SQLDomainUser -UserState PreAuthNotRequired||Yes|
|Get-SQLDomainUser -UserState PwLastSet 90||Yes|
|Get-SQLDomainUser -UserState PwNeverExpires||Yes|
|Get-SQLDomainUser -UserState PwNotRequired||Yes|
|Get-SQLDomainUser -UserState PwStoredRevEnc||Yes|
|Get-SQLDomainUser -UserState SmartCardRequired||Yes|
|Get-SQLDomainUser -UserState TrustedForDelegation||Yes|
|Get-SQLDomainUser -UserState TrustedToAuthForDelegation||Yes|


**Examples:** 

	LDAP query will run as the SQL Server service account using an ad-hoc query, but assumes that the domain user is a sysadmin:
	Get-SQLDomainUser -Verbose -Instance MSSQLSRV04\SQLSERVER2014 -UseAdHoc 

	LDAP query will run as the current domain user using an ad-hoc query, but the SQL login provided must be a sysadmin.
	Get-SQLDomainUser -Verbose -Instance NETSPI-419-SSU\SQLSERVER2017 -Username sa -Password 'abc$123!' -UseAdHoc  

	LDAP query will run as the provided domain user using a SQL Server link, but assumes that current domain user is a sysadmin.	
	Get-SQLDomainUser -Verbose -Instance MSSQLSRV04\SQLSERVER2014 -LinkUsername 'demo\administrator' -LinkPassword 'Wecandoitnow!'

	LDAP query will run as the provided domain user using a SQL Server link, but the SQL login provided must be a sysadmin.
	Get-SQLDomainUser -Verbose -Instance MSSQLSRV04\SQLSERVER2014 -Username sa -Password 'Pass123!' -LinkUsername 'demo\administrator' -LinkPassword 'BestPasswordEver!' 
	
**Roadmap:**
	
	TBD   