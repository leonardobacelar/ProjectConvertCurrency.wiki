Need to install the packages nuget:

<ul>
<li><a href="https://www.nuget.org/packages/EntityFramework/6.1.3" >EntityFramework</a></li>
<li><a href="https://nlog-project.org/download/">NLog</a></li>
</ul>
 
In the web.config configuration file, enter the name of the local sql server data source

<h2>Usage</h2>

post query the exchangeratesapi api and record the transaction

` post  /Transactions/create `



get the list of all transactions

` get   /Transactions/Index `



 
get the details da transactions

` get   /Transactions/Details/? `
