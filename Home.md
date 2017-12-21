### Notification:
This forked repo is based on Gill's course "**Building an Enterprise Application with ASP.NET Core MVC**" at https://app.pluralsight.com/library/courses/aspdotnet-core-mvc-enterprise-application/table-of-contents


I fixed the issue occurred when running update-database in the package maanager:
_Unable to create an object of type 'AppDbContext'. Add an implementation of 'IDesignTimeDbContextFactory' to the project_.

And I also appended few missing change needed when upgrading from core 1.* to core 2.0. Thanks Gill for your a lot of excellent courses on Pluralsight that I learned. 

The following are key references for this fix. 

1. https://docs.microsoft.com/en-us/aspnet/core/migration/1x-to-2x/
1. https://docs.microsoft.com/en-us/aspnet/core/migration/1x-to-2x/identity-2x
1. https://stackoverflow.com/questions/45782446/unable-to-create-migrations-after-upgrading-to-asp-net-core-2-0
1. https://elanderson.net/2017/09/unable-to-create-an-object-of-type-applicationdbcontext-add-an-implementation-of-idesigntimedbcontextfactory/

And plus another Pluralsight course "**Upgrading Your ASP.NET Core 1.x Web API to 2.0**" at https://app.pluralsight.com/library/courses/aspdotnet-core-2-upgrading-web-api/table-of-contents

Enjoy watching Gill's this course "Building an Enterprise Application with ASP.NET Core MVC" from Pluralsight. 🥇 👍 