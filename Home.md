![PowerUpSQLLogo](https://github.com/NetSPI/PowerUpSQL/blob/master/images/PowerUpsQL-2018-M.png) 
<bR>**A PowerShell Toolkit for Attacking SQL Server**

PowerUpSQL includes functions that support SQL Server discovery, weak configuration auditing, privilege escalation on scale, and post exploitation actions such as OS command execution. It is intended to be used during internal penetration tests and red team engagements. However, PowerUpSQL also includes many functions that can be used by administrators to quickly inventory the SQL Servers in their ADS domain and perform common threat hunting tasks related to SQL Server.

Note: PowerUpSQL is able to attack SQL Servers through direct connections.  It currently does not support SQL injection capabilities. For tips on SQL injection check out the [NetSPI SQL Injection Wiki](https://sqlwiki.netspi.com/).

# Introduction
Below are a few resources to get you started with PowerUpSQL!
* [Overview](https://github.com/NetSPI/PowerUpSQL/wiki/Overview-of-PowerUpSQL)
* [Setup](https://github.com/NetSPI/PowerUpSQL/wiki/Setting-Up-PowerUpSQL)
* [PowerUpSQL Cheat Sheet](https://github.com/NetSPI/PowerUpSQL/wiki/PowerUpSQL-Cheat-Sheet)
* [UNC Injection Cheat Sheet](https://github.com/NetSPI/PowerUpSQL/wiki/SQL-Server---UNC-Path-Injection-Cheat-Sheet)

## PowerUpSQL Talks
Below PowerUpSQL presentation slides.  Most of them also cover general SQL Server security topics.
* 2017 SEPT [DerbyCon7 Slides](https://www.slideshare.net/nullbind/beyond-xpcmdshell-owning-the-empire-through-sql-server)
* 2017 May [Secure360 Slides](https://www.slideshare.net/nullbind/2017-secure360-hacking-sql-server-on-scale-with-powershell)
* 2017 May [THOTCON Slides](https://www.slideshare.net/nullbind/2017-thotcon-hacking-sql-servers-on-scale-with-powershell)
* 2016 OCT [Arcticcon Slides](http://www.slideshare.net/nullbind/2016-arcticcon-hacking-sql-server-on-scale-with-powershell-v2)
* 2016 OCT [PASS Webinar Video](https://youtu.be/npoORzfP7rw)
* 2016 SEPT [DerbyCon6 Slides](http://www.slideshare.net/nullbind/derbycon2016-hacking-sql-server-on-scale-with-powershell)
* 2016 SEPT [DerbyCon6 Video](https://www.youtube.com/watch?v=xLbPztByc8M)
* 2015 APR [OWASP Slides](https://www.slideshare.net/nullbind/10-deadly-sins-of-sql-server-configuration-final)
* 2015 APR [OWASP Video](https://www.youtube.com/watch?v=jax4dE1UgB4)

## PowerUpSQL Blogs
Below is a list of PowerUpSQL blogs. Each blog is focused on performing a specific SQL Server attack using PowerUpSQL.

* [Introduction to PowerUpSQL](https://blog.netspi.com/powerupsql-powershell-toolkit-attacking-sql-server/)
* [Blindly Discover SQL Server Instances](https://blog.netspi.com/blindly-discover-sql-server-instances-powerupsql/)
* [Finding Sensitive Data on Domain SQL Servers](https://blog.netspi.com/finding-sensitive-data-domain-sql-servers-using-powerupsql/)
* [Finding Weak Passwords for Domain SQL Servers on Scale](https://blog.netspi.com/identifying-domain-sql-servers-configured-with-weak-passwords-on-scale-using-powerupsql/)
* [Finding Default Passwords Associated with Application Specific Instances](https://blog.netspi.com/attacking-application-specific-sql-server-instances/)
* [Get Sysadmin as Local Admin](https://blog.netspi.com/get-sql-server-sysadmin-privileges-local-admin-powerupsql/)
* [Get Windows Auto Login Passwords via SQL Server](https://blog.netspi.com/get-windows-auto-login-passwords-via-sql-server-powerupsql/)
* [Establishing Registry Persistence via SQL Server](https://blog.netspi.com/establishing-registry-persistence-via-sql-server-powerupsql/)
* [Establishing Persistence via SQL Server Triggers](https://blog.netspi.com/maintaining-persistence-via-sql-server-part-2-triggers/)
* [Crawling SQL Server Links](https://blog.netspi.com/sql-server-link-crawling-powerupsql/)
* [Using SQL Server to Attack Forest Trusts](http://www.labofapenetrationtester.com/2017/03/using-sql-server-for-attacking-forest-trust.html)
* [Attacking SQL Server CLR](https://blog.netspi.com/attacking-sql-server-clr-assemblies/)
* [Bypassing SQL Server Logon Trigger Restrictions](https://blog.netspi.com/bypass-sql-logon-triggers/)
* [SQL Server as a C2](https://blog.netspi.com/databases-and-clouds-sql-server-as-a-c2/)
* [Dumping Active Directory Information with SQL Server](https://blog.netspi.com/dumping-active-directory-domain-info-with-powerupsql/)

## PowerUpSQL Videos
Below is a list of PowerUpSQL videos. Each video is focused on performing a specific SQL Server attack using PowerUpSQL.

* [Discover SQL Server Instances](https://www.youtube.com/watch?v=HFYdGgOb32o)
* [Audit Configurations](https://www.youtube.com/watch?v=b1gb3v1WWmo)
* [SQL Login to Sysadmin-Auto](https://www.youtube.com/watch?v=gPbxLqSdiuk)
* [SQL Login to Sysadmin-LoginEnum+PwGuess](https://vimeo.com/216061453)
* [SQL Login to Sysadmin-Link Crawling 1](https://www.youtube.com/watch?v=7_5E0enLQ9U)
* [SQL Login to Sysadmin-Link Crawling 2](https://vimeo.com/216061423)
* [SQL Login to OS Admin-UNC Path Injection](https://www.youtube.com/watch?v=a07OcFkeu8w)
* [OS Admin to Sysadmin-Impersonation](https://vimeo.com/216061463)
* [Find Sensitive Data](https://www.youtube.com/watch?v=EfQHaYu_OyU)
* [DerbyCon 2017 Talk](https://m.youtube.com/watch?v=A_KC6q1vEr0)
* [Domain User to SQL Sysadmin - UNC Injection](https://youtu.be/Th3-lBc-J1I)

## Function Categories
Below is a list of PowerUpSQL function categories. The categories are loosely mapped to common SQL Server attack workflows.  Each page contains a list of the associated functions that can be used during testing.  
* [Discovery](https://github.com/NetSPI/PowerUpSQL/wiki/Discovery-Functions)
* [Active Directory Recon](https://github.com/NetSPI/PowerUpSQL/wiki/Active-Directory-Recon-Functions)
* [Audit](https://github.com/NetSPI/PowerUpSQL/wiki/Audit-Functions)
* [Attack](https://github.com/NetSPI/PowerUpSQL/wiki/Primary-Attack-Functions)
* [Password Recovery](https://github.com/NetSPI/PowerUpSQL/wiki/Password-Recovery-Functions)
* [Persistence](https://github.com/NetSPI/PowerUpSQL/wiki/Persistence-Functions)
* [Data Exfiltration](https://github.com/NetSPI/PowerUpSQL/wiki/Data-Exfiltration-Functions)
* [Core](https://github.com/NetSPI/PowerUpSQL/wiki/Core-Functions)
* [Common](https://github.com/NetSPI/PowerUpSQL/wiki/Common-Functions)
* [Utility](https://github.com/NetSPI/PowerUpSQL/wiki/Utility-Functions)
* [Third Party](https://github.com/NetSPI/PowerUpSQL/wiki/Third-Party-Functions)