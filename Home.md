![PowerUpSQLLogo](https://github.com/NetSPI/PowerUpSQL/blob/master/images/PowerUpsQL-2018-M.png) 

## PoewrUpSQL will be at the Black Hat USA 2018 Arsenal on Aug 09 @ 10:00
* [If you're at  Black Hat come check it out!](https://www.blackhat.com/us-18/arsenal.html#powerupsql-a-powershell-toolkit-for-attacking-sql-serversin-enterprise-environments) 
* [T-shirts](https://raw.githubusercontent.com/NetSPI/PowerUpSQL/master/images/blackhat2018_PowerUpSQL_shirt.jpg) and [Stickers](https://raw.githubusercontent.com/NetSPI/PowerUpSQL/master/images/blackhat2018_PowerUpSQL_stickers.jpg) will be available as supplies last.

### PowerUpSQL: A PowerShell Toolkit for Attacking SQL Server

The PowerUpSQL module includes functions that support SQL Server discovery, auditing for common weak configurations, and privilege escalation on scale.  It is intended to be used during internal penetration tests and red team engagements. However, PowerUpSQL also includes many functions that could be used by administrators to quickly inventory the SQL Servers in their ADS domain.

Important Note: PowerUpSQL is used for direct attacks against SQL Server.  Currently it does not support SQL Injection.  For information on attacking SQL Server through SQL injection check out the [NetSPI SQL Injection Wiki](https://sqlwiki.netspi.com/).

**PowerUpSQL was designed with six objectives in mind:**
* Easy Server Discovery: Discovery functions can be used to blindly identify local, domain, and non-domain SQL Server instances on scale.
* Easy Server Auditing: The Invoke-SQLAudit function can be used to audit for common high impact vulnerabilities and weak configurations using the current login's privileges.  Also, Invoke-SQLDumpInfo can be used to quickly inventory databases, privileges, and other information.
* Easy Server Exploitation: The Invoke-SQLEscalatePriv function attempts to obtain sysadmin privileges using identified vulnerabilities. 
* Scalability: Multi-threading is supported on core functions so they can be executed against many SQL Servers quickly.
* Flexibility: PowerUpSQL functions support the PowerShell pipeline so they can be used together, and with other scripts.
* Portability: Default .net libraries are used and there are no dependencies on SQLPS or the SMO libraries. Functions have also been designed so they can be run independently. As a result, it's easy to use on any Windows system with PowerShell v3 installed.

### Author, Contributors, and License
* Author: Scott Sutherland (@_nullbind), NetSPI - 2018
* Major Contributors: Antti Rantasaari, Eric Gruber (@egru), Thomas Elling (@thomaselling)
* Contributors: Alexander Leary (@0xbadjuju), @leoloobeek, Andrew Luke(@Sw4mpf0x), Mike Manzotti (@mmanzo_), and @ktaranov
* License: BSD 3-Clause
* Required Dependencies: None