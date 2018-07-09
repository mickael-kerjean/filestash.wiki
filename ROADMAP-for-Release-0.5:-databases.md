






>


TODO:
- [ ] Mysql Connector
- [ ] Postgres Connector
- [ ] Form editor

> SQL is powerfull but nobody can become a ninja overnight. 
>
> Me

There's value to provide access to the data in your database to more people involve in your business. Unfortunatly, people with knowledge of SQL outside the IT department isn't the norm. That's why we're planning on creating new backends for nuage that let anyone connect to your database with a Dropbox kind of experience making nuage a fine admin backend solution for people who have no idea how to write a SQL query without having to create fully custom backend.

[GIF]

A large inspiration for this release comes from the Python world with the Django admin site which lets you create admin site automatically (if you use Django). The value of proposition is:
- no configuration required
- can be use by anyone without technical expertise
- works everywhere on every device

What's new in v0.3:
- a structure for your data that makes sense for non technical user where: 
  - databases are seen as folders
  - tables are seen subfolders
  - row are files that open up as an editable form created by querying your internal schema 
- db views: views are visible within nuage and are read only
- foreign key: links are created within nuage to reach data accessible from foreign keys. *Notes*: A lot of application don't implement foreign keys at the database level but at the application level. This horrendous flacky practise despite being very widely used (wordpress, joomla, ...) isn't supported by nuage.

[demo]

Using nuage is a 5 minutes job:
1. 3 minutes: to have a look at the [demo]()
2. 1 min30: to decide wether if you want to selfhost on your server, our servers, other people servers
3. 0m30s: for the actual install

Hope you enjoy nuage `:)`