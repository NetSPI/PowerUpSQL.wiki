Using the OLE DB ADSI provider, these function can be used to query Active Directory for a list of domain users, computer, and other configuration information.  Each function can execute the LDAP query through a SQL Server link (OpenQuery) or AdHoc query (OpenRowset).  Use the -UseAdHoc flag to switch between modes. All function require the sysadmin role or the privileges to execute an ad-hoc query or create a link.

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