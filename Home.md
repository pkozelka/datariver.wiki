# Datariver

Datariver is a tool for relational databases, helping with schema migrations in sync with application updates.

This purpose is equal, or at least similar, to existing tools like `liquibase`, `flyway` or `dbmaintain`.

## Why another tool?

All the mentioned tools are based on tracking *history of changes*. 
This history is stored in a dedicated table, which helps the tool to determine which scripts need to be executed and which are already in.

When you use this on multiple database instances, all of them are eventually in the same state (except for the data content, of course). That's perfect, and that's why they exist.

However, if you look into their track of changes, you'll see that it is also the same. Very old instance, deployed with version 1.0.0 of the application, has the same database migrations history as a newer one, which started with version `123.4.5` of the application. Even if the model has changed frequently.

This is because the tools ensure the **same final state** by enforcing the **same history**. This is quite safe in many situations, but has some disadvantages, especially when the migration chain gets long:

* installation of new instance gets slower with every new version
* the history in database does not reflect reality
* the developer does not have a "current state" data model - unless he makes extra effort to get that

To overcome these problems, Datariver proposes a different approach - **track database states**.
