---
title: Connecting a database
description: Let agents answer questions from your own PostgreSQL, MySQL, MariaDB, SQL Server or SQLite data, with a login that can only read.
order: 3
---

# Connecting a database

C5 can connect to a database you already have, so that agents can look things up in it: "How many
orders came in last week?", "Which invoices are still open?". Agents write the questions in SQL,
the language databases use. You do not have to.

| Type | Also for |
| --- | --- |
| [**PostgreSQL**](#postgresql) | Amazon RDS and Aurora, Supabase, Neon, TimescaleDB |
| [**MySQL**](#mysql-and-mariadb) | Amazon RDS and Aurora for MySQL, Google Cloud SQL, PlanetScale |
| [**MariaDB**](#mysql-and-mariadb) | MariaDB 10.4 and later |
| [**Microsoft SQL Server and Azure SQL**](#microsoft-sql-server-and-azure-sql) | SQL Server 2016 and later, Azure SQL Database and Managed Instance |
| [**SQLite file**](#sqlite-file) | A database that is one file on this computer |

You can add as many as you like. Each has its own name, login and limits, and **agents can only
read** unless you decide otherwise.

Only an administrator, using C5 on the machine itself, can add, test, change, turn on or delete a
connection. Everyone else sees its name, its type, whether agents may change data, and whether it
last worked, but not its host or login.

## Add one

1. Make a login for C5 that can only read. The statements for each type are [below](#postgresql).
   A SQLite file needs none.
2. Go to **Settings › Extensions** and select **Add Extension**.
3. Under **Curated Marketplace**, open the list and pick the type. The types are in the group
   **Databases**, at the end.
4. If your database or its host shows you an address, such as
   `postgresql://c5_reader@db.example.com:5432/shop`, paste it into **Paste an address** and select
   **Fill in the fields**. For SQL Server, the text Azure shows (`Server=tcp:...;Database=...`)
   works too. The address is read on the page and not kept. If it has no password in it, or only an
   example such as `[YOUR-PASSWORD]`, enter the password yourself. Without an address, fill in the
   fields by hand.
5. Give it a **Name**. Agents see it, and their tools are named after it, so choose one that says
   what is in the database.
6. Leave **What agents may do** at **Only read**.
7. Select **Test connection** (see [What the test tells you](#what-the-test-tells-you)).
8. When it says **It works**, select **Add connection**.
9. The connection is in the list, **paused**. Turn on its switch when agents should use it.

Then ask an agent something about your data. C5 asks you before an agent uses the connection, as it
does for any other tool. See [Permissions](/c5/security/permissions).

## PostgreSQL

| Field | What to enter |
| --- | --- |
| **Host** | The name or address of the machine the database runs on. A database on this computer is `localhost` |
| **Port** | 5432, unless yours is different |
| **Database** | Its name on the server. One connection reaches one database |
| **User name**, **Password** | The login, best one that can only read |
| **Encryption** | See [Encryption](#encryption) |

**A login that can only read.** Run this as the user that owns the tables, with your database's name
and a password of your own:

```sql
CREATE ROLE c5_reader LOGIN PASSWORD 'choose-a-password';
ALTER ROLE c5_reader SET default_transaction_read_only = on;
GRANT CONNECT ON DATABASE "your_database" TO c5_reader;
GRANT USAGE ON SCHEMA "public" TO c5_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA "public" TO c5_reader;
ALTER DEFAULT PRIVILEGES IN SCHEMA "public" GRANT SELECT ON TABLES TO c5_reader;
```

Repeat the last three lines for each other schema agents should read. The last line covers tables
that are made later, but only those made by the user who runs it. If that user may not create
logins, let an administrator of the database run the first two lines.

Under **More options**:

- **Schemas shown**: which schemas are listed for agents, separated by commas. Empty lists every
  schema the login may use. It is not a lock: a statement can still name another schema the login
  may read. To keep a schema closed, do not give the login access to it.
- **Other functions allowed**: see [Limits and functions](#limits-and-functions).

## MySQL and MariaDB

| Field | What to enter |
| --- | --- |
| **Connect through** | **The network**, or **A socket file on this computer** for a server here that does not listen on the network |
| **Host**, **Port** | Where the database runs. The usual port is 3306. They are not needed with a socket file |
| **Socket file** | Only with a socket file: its full path, such as `/tmp/mysql.sock`. `SELECT @@socket` on the server names it |
| **Database** | Its name on the server. One connection reaches one database |
| **User name**, **Password** | The login, best one that can only read |
| **Encryption** | See [Encryption](#encryption) |

**A login that can only read.** Run this as an administrator of the database, with your database's
name and a password of your own:

```sql
CREATE USER 'c5_reader'@'%' IDENTIFIED BY 'choose-a-password';
GRANT SELECT, SHOW VIEW ON `your_database`.* TO 'c5_reader'@'%';
```

`%` lets the login in from any computer. To allow only the computer C5 runs on, write its address
there instead, in both lines.

## Microsoft SQL Server and Azure SQL

| Field | What to enter |
| --- | --- |
| **Host**, **Port** | Where the database runs. The usual port is 1433 |
| **Database** | Its name on the server. One connection reaches one database |
| **Sign in with** | **A SQL Server login**, the default; **A Windows domain account**; or **Microsoft Entra ID, with an app registration** |
| **User name**, **Password** | For a login or a domain account: its name and its password. A domain account also needs its **Domain** |
| **Directory (tenant) ID**, **Application (client) ID**, **Password** | For Microsoft Entra ID: the two IDs of the app registration, and its client secret |
| **Encrypt the connection** | On by default. Azure SQL accepts encrypted connections only |
| **Accept a certificate nobody vouches for** | Off by default. A new SQL Server signs its own certificate, and C5 refuses it until you turn this on. C5 then cannot tell whether the right server answers, so do it only for this computer or a network you trust |

C5 cannot use the Windows account you are signed in to this computer with: enter the account's name
and password. With Microsoft Entra ID, C5 signs in as an app, not as a person, so no browser opens.

> **Warning**
> SQL Server has no mode in which a connection can only read. C5 checks every statement and takes
> back whatever it did, but only a login that can only read keeps everything out. Use one here in
> particular.

**A login that can only read, on SQL Server.** Run this as an administrator of the server:

```sql
CREATE LOGIN c5_reader WITH PASSWORD = 'choose-a-password';
USE [your_database];
CREATE USER c5_reader FOR LOGIN c5_reader;
ALTER ROLE db_datareader ADD MEMBER c5_reader;
GRANT SHOWPLAN TO c5_reader;
```

**On Azure SQL Database**, connect to the database itself, not to `master`, and run this:

```sql
CREATE USER c5_reader WITH PASSWORD = 'choose-a-password';
ALTER ROLE db_datareader ADD MEMBER c5_reader;
GRANT SHOWPLAN TO c5_reader;
```

**With Microsoft Entra ID**, connect to the database as its Microsoft Entra administrator, and use
the name of your app registration:

```sql
CREATE USER [your-app-name] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [your-app-name];
GRANT SHOWPLAN TO [your-app-name];
```

`SHOWPLAN` lets agents see how the database would run a query. Everything else works without it.

Under **More options**:

- **Instance name**: only when the server runs several instances. C5 then asks the server's SQL
  Server Browser for the port, and does not use the one in **Port**. If you know the port, enter it
  and leave this empty.
- **Certificate of the authority (CA)**: only when your own authority signed the server's
  certificate.
- **Ask for a read-only copy**: for an availability group or a tier with read replicas. C5 asks to be
  sent to a copy that only answers questions. Off by default.
- **Hosts the server may send C5 on to**: a server can pass a connection on to another host. C5
  follows only to the same host, within Azure SQL, or to a host you name here.
- **Other functions allowed**: see [Limits and functions](#limits-and-functions).

## SQLite file

Enter the full path of the **File**, starting with `/` or `~`. There is no user and no password.

The file has to be in a folder agents may read: the **Agent Working Folder**, a **Development
Folder**, a QMD Data Folder, or one of the **Permitted Directory Paths** for reading. To let agents
change it, a QMD Data Folder is not enough, and a permitted folder has to be one for writing. C5
checks this again each time it opens the file.

C5 does not open its own databases or copies of them, files in hidden folders, or places that hold
passwords. It cannot open an encrypted SQLite file.

## Encryption

For PostgreSQL, MySQL and MariaDB, **Encryption** has three choices:

| Choice | What it does |
| --- | --- |
| **Encrypted, and the server is checked** | The default. The connection is encrypted, and the server has to prove that it is the one you named |
| **Encrypted, server not checked** | Nobody can read along, but C5 cannot tell whether the right server answers |
| **Not encrypted** | Anyone on the way can read the password and the data. Only for this computer or a network you trust |

If the server's certificate was signed by your own authority, or by your hosting provider's, add
that authority's certificate under **Certificate of the authority (CA)**: paste it, or select
**Choose a file**. A file with many certificates works as it is. Never add a private key; C5 refuses
a file that holds one.

## Limits and functions

Every type has these under **More options**:

| Option | Default | Range |
| --- | --- | --- |
| **Rows in one answer, at most** | 200 | 1 to 5000 |
| **Seconds one statement may run** | 30 | 1 to 300 |

**Other functions allowed** is there for every type except SQLite. C5 lets a statement call only
functions it knows to read. If you have functions of your own, name them here with their schema,
separated by commas. Add only functions you are sure change nothing.

## What the test tells you

**Test connection** saves nothing and takes at most 20 seconds. It says which user C5 is signed in
as, the version of the database, how many tables and views that login can see, whether the
connection is encrypted, and whether the login can change data.

If it says _This login can change data. A read-only login is safer._, open **Statements that make
one**. You find the statements from this page there, filled in with your database's name. **Copy the
statements**, run them at the database with a password of your own, and enter the new login in C5.

C5 checks every statement an agent sends, and where the database has a read-only mode it uses that
too. A login that can only read is the strongest lock, because the database itself then refuses
everything else, including what a view or a function of your own would do.

A hosted service can limit what its logins may do, or which addresses may connect. Test the
connection with the login you mean to use before you turn it on.

You can test a saved connection at any time with **Test connection** on its row. The row also shows
when the connection **last worked** or **last failed** since C5 was started, whether you tested it or
an agent used it.

## Letting agents change data

Choose **Read, and change data** to let agents add, change and delete rows as well. The login needs
the right to do that at the database too. Then:

- **A person is asked every time.** The question shows the statement, the database, and how many rows
  it touches now when C5 can count them. It says so when a statement has no condition and applies to
  every row. The only answers are **Approve Once** and **Deny**: no **Always Allow** and no switch at
  **On** skips the question.
- **Scheduled work cannot change data**, and neither can a gateway that uses C5's tools through its
  MCP host, because nobody is there to ask. The agent is told to put the statement in its answer
  instead.
- **Only rows.** Agents cannot create, alter or drop tables, or manage users.
- **C5 cannot undo a change.** Your database's own backups can.

If a change is stopped, or the connection is lost, while the database is saving it, C5 says that it
did not hear whether the change was saved. Look at the data before you let the agent try again. In
MySQL and MariaDB, tables of the older MyISAM kind keep the part of a failed change that was already
made.

## What agents see

Each connection gives agents tools that begin with `db_` and the connection's name: to list the
tables, describe one, run a query and explain how a query would run, and, when you allow it, to
change data. They are listed under **Master Tool Authorizations** like those of any extension, so
you can hold them back for everyone or for one agent (see
[Turning individual abilities on and off](/c5/tools/mcp-servers#turning-individual-abilities-on-and-off)).

- **An answer has limits.** It stops at the row limit, or at about 100,000 characters, and says so. A
  text longer than 4,000 characters is cut, and in a very wide table shorter ones are too. A list
  shows at most 500 tables.
- **Large decimal numbers from SQL Server**, of more than 15 digits, are rounded, and the answer
  says in which columns. When every digit counts, ask the agent to read them as text.
- **What a database returns counts as untrusted content**, like a web page, because somebody outside
  may have written it. Agents can go on reading the database after that, but riskier actions ask a
  person. See [After untrusted content](/c5/tools/what-tools-do#after-untrusted-content).
- **A value that looks like an order to an agent is withheld** while **Prevent Prompt Injection** in
  **Settings › Guardrails** is on, as it is by default. In a long text it can be only the passage. The
  other values of the answer stay.
- **Personal data in a question is stopped.** While **Block PII Exfiltration** in **Settings ›
  Guardrails** is on, as it is by default, a statement that holds a secret or personal data, such as
  an email address, is not run. Ask by something else, such as a customer number or a date.
- **C5's records keep the statement** with `?` in place of each value, and the number of rows. They do
  not keep the rows. What an agent writes in its answer stays in the chat or task as usual.
- **You can stop a statement.** Stopping the chat, cancelling the task or switching **Tool Use** off
  also stops a statement that is running.

## Where the password is kept

The password is kept in C5's configuration file, `~/.growther/config/c5.yaml`, which only the
account C5 runs as can read. Like the other keys in that file, it is not encrypted there. It is
never shown again, and agents and extensions do not get it. Deleting the connection deletes it.

## Change, pause or delete one

- **Edit** on its row opens the same form. The password box is empty: leave it empty to keep the
  stored password. If you change where the connection goes, how it is encrypted or who signs in,
  enter the password again. C5 then pauses the connection and forgets what agents were allowed to do
  with it, so test it and turn it on again. Other changes act at once when you select **Save
  changes**.
- **The switch** pauses it, and C5 disconnects.
- **The delete button** removes the connection, its password and every permission given for its
  tools. Your database is not touched.

If the database restarts or cannot be reached for a while, there is nothing to do in C5: the next
question connects again.

## Moving from the older PostgreSQL extension

If you have **PostgreSQL Database**, an extension by other makers that they no longer maintain, it
keeps working, and its row offers a move:

1. Select **Move to the new connector** on its row. C5 copies its address and password into a new
   connection, paused, and tests it.
2. If the test works, select **Delete the old one**, or **Keep it for now**. If it does not, the
   extension stays as it is: select **Edit** on the new connection and correct it there.
3. Turn the new connection on.

Permissions you gave the old extension's tools do not count for the new connection. If C5 says that
the database offers no encryption, or that its certificate could not be checked, the new connection
still works. Select **Edit** on it to add the authority's certificate.

## When it does not connect or answer

| What C5 says | What to do |
| --- | --- |
| _The host name was not found_ | Check its spelling, and that this computer is on the network or VPN the database needs |
| _Nothing answered at that host and port_ | Check the host and port, that the database is running, and that it accepts connections from this computer |
| _The database did not answer in time_ | A firewall, or your host's list of allowed addresses, probably does not let this computer in |
| _The database refused the login_ | Check the user name and password, and that this login may connect from this computer. If MySQL or MariaDB _may also accept this login only over an encrypted connection_, set **Encryption** to one of the encrypted choices |
| _The database does not take this login from this machine_ | For PostgreSQL, add a rule for the login and this computer's address to the server's `pg_hba.conf`, or allow the address at your host. If the message speaks of encryption, turn that on first |
| _This login signs in by a method C5 does not have_ | Give the login a password method: `caching_sha2_password` in MySQL, `mysql_native_password` in MariaDB |
| _The password of this login has expired_, or _This login is locked_ | Set a new password, or unlock the login, at the database. Then enter the password under **Edit** |
| _There is no database of that name, or this login may not open it_ | Check the name, and give the login the right to connect to it |
| _The database accepts encrypted connections only_ | Turn encryption on for the connection |
| _The database does not offer encrypted connections_ | Turn encryption on at the server, or choose **Not encrypted** if the database is on this computer or a network you trust |
| _The server's certificate could not be verified_ | Add the certificate of the authority; many hosts offer it for download. **Host** has to be the name in the certificate. For a new SQL Server on your own network, turn on **Accept a certificate nobody vouches for** |
| _C5 and the database could not agree on an encryption_ | The server knows only TLS 1.1 or older. Update it, or set it to allow TLS 1.2 |
| _The SQL Server Browser did not answer_ | Start the SQL Server Browser service on the server, or enter the port and leave **Instance name** empty |
| _The server sent the connection on to another host_ | If that host is right, add it to **Hosts the server may send C5 on to** |
| _The Azure firewall does not let this machine in_ | Add this computer's address in the server's networking settings in Azure |
| _The database is not available at the moment_ | An Azure database that was paused needs about a minute to wake up. Try again then |
| _Microsoft Entra ID let the app in, and the database does not know it_ | Make a user for the app in the database, with [the statements above](#microsoft-sql-server-and-azure-sql) |
| _That is one of C5's own ports, not a database_ | Enter the port of the database |
| _C5 is set to work offline_ | Only databases on this computer or a private network can be reached. See [Network and egress](/c5/configuration/network#turn-off-every-outbound-connection) |
| _The file has to be inside …_ | Move the SQLite file into one of the folders named, or add its folder to the **Permitted Directory Paths** in **Settings › Extensions** |
| _That file is not a SQLite database, or it is an encrypted one_ | Check the path. C5 cannot open an encrypted file |
| _Another program is using the file_ | Close the other program, or wait until it has finished writing |
| _The statement was not run: the function … is not one C5 knows to read only_ | If it is a function of your own that only reads, add it under **Edit › More options › Other functions allowed** |
| _The statement was stopped: it ran longer than this connection's time limit_ | Ask for less at once, or raise **Seconds one statement may run** |
| _The answer is too large to give_ | Ask for fewer columns, for one schema, or for a part of a table's name |
| _The database has no free connection for this login_ | Wait, or raise the number of connections the login may have at the database |
| _The database closed the connection_ | The server stopped or restarted. Ask again when it is back |
| _C5 did not hear whether it was saved_ | Look at the data in your database first. Repeat the change only if it is not there |

## Where to go next

- [MCP servers](/c5/tools/mcp-servers) — the other extensions on the same tab.
- [Permissions](/c5/security/permissions) — who may change what, and when agents ask.
- [Egress gateway](/c5/security/egress-gateway) — how C5 watches what leaves your computer.
