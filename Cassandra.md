# Cassandra
## Cassandra Overview
### What is Apache Cassandra?
#### Cassandra Overview
- Open source distributed database management system for handling huge amounts of data across many commodity systems
- Cassandra is a “NoSQL” or “Non-Relational” database and  can be described as a mix between a “Key-value Store” and a “Column-Orientated” database

#### Where Did Cassandra Come From?
- Cassandra was initially created at Facebook
- Combination of Google Big Table and Amazon Dynamo
- It was created to power the “Inbox Search” feature
- Cassandra was released as open source in July of 2008
- It became an Apache Incubator project in February of 2009 and It became a full level project a year after that

#### Cassandra Architecture
- Built with the understanding that hardware & software failures can happen
- Peer to Peer Architecture
- All nodes are the same
- Read/Write Anywhere
- Gossip Protocol
- Commit Log Captures All Activity
- Well suited for cloud deployments

#### Features of Cassandra
- **Decentralized** – No master & no single point of failure. Data is distributed across the cluster
- **Replication** – Tailored for multiple-data center deployment
- **Scalability** – New machines can easily be added with no downtime or interruption
- **Fault Tolerance** – Failed nodes can be replaced with no downtime
- **Cassandra Query Language (CQL)** – An SQL-like alternative

#### CQL (Cassandra Query Language)
- CQL is very similar to SQL (Structured Query Language) in terms of syntax and commands
- Statements directly change data and/or change the way data is stored
- All statements end with a semi-colon

```sql
SELECT * FROM sampletable;
```

#### Who Uses Cassandra?
- Facebook
- WalmartLabs
- Constant Contact
- Digg
- AppScale
- Netflix
- Twitter
- Zoho
- IBM
- FormSpring
- Cisco WebEx
- Rackspace
- OpenX
- Adobe
- Comcast
- eBay

#### Easy Data Distribution
- Maximum flexibility when distributing data
- Easy to replicate across multiple datacenters
- Easy to replicate in the cloud
- Read and write to any node and all changes will sync automatically

#### More Advantages
- **Always On Architecture** – Continuous availability with no downtime
- **Faster linear- scale performance**
- **Operational Simplicity** – Administration is simplified
- **Transaction Support**
- **No new equipment required** - Very economical

#### How Is Data Stored?
- **Keyspaces** – A Keyspace is similar to a “Schema”
- **Columns** – A “Column Family” is similar to a “Table” in a relational database except much more flexible
- Cassandra encourages “**Denormalization**” as oppose to relational “**Normalization**    ”
- **Columns** can be created on the fly

### Cassandra Data Model
#### Types of NoSQL Databases
- Key-Value Store*
- Document Databases
- Column Databases*
- Graph Databases

#### The Data Model
- **Cassandra** is sort of in its own data model class but can be described as a hybrid of a “**Key-value Store**” and a “**Column-Orientated**” database
- **Cassandra** was modeled after Google’s “**Big Table**” and Amazon’s “**Dynamo**”
- Cassandra even has similarities to a “**Relational Database**” , but much more flexible

#### Keyspaces
- A **Keyspace** is a “container” for your data
- Similar to a **Schema** in an RDBMS
- Used to group **Column** Families together
- Typically, a **Cluster** has one **Keyspace** per application
- **Replication** is controlled on a per-keyspace basis

#### Column Family
- A “**Column Family**” is similar to a “**Table**” in a RDBMS because it has columns and rows
- Relational database tables use a predefined, fixed schema. Column families do not which makes them very flexible
- Cassandra’s data model promotes “**Denormalization**” which is the complete opposite of the relational database

#### Example
```
+----------------------------------------------------------------------+  
|                          KeySpace                                    |  
|    +------------------------------------------------------------+    |  
|    |            Column  Family                                  |    |  
|    |                                                            |    |  
|    |     ID  |  NAME     |  DOB   |    LOCATION                 |    |  
|    |  -------+-----------+--------+--------------------------   |    |  
|    |         |           |        |                             |    |  
|    |  -------+-----------+--------+--------------------------   |    |  
|    |         |           |        |                             |    |  
|    |  -------+-----------+--------+--------------------------   |    |  
|    |         |           |        |                             |    |  
|    +------------------------------------------------------------+    |  
+----------------------------------------------------------------------+  
```

#### Static & Dynamic Columns

- Static

  ```
  +----------------------------------------------------------------------+  
  |    row keys     columns ...                                          |  
  |    +-----------+----------+--------------+-------------+--------+    |  
  |    |           | name     | email        |  address    | state  |    |  
  |    |  jbellis  +----------+--------------+-------------+--------+    |  
  |    |           | jonathan | jb@ds.com    |  123 main   | TX     |    |  
  |    +-----------+----------+--------------+-------------+--------+    |
  |    |           | name     | email        |  address    | state  |    |  
  |    |  dhutch   +----------+--------------+-------------+--------+    |  
  |    |           | daria    | dh@ds.com    |  45 2nd st  | CA     |    |  
  |    +-----------+----------+--------------+-------------+--------+    |  
  |    |           | name     | email        |                           |  
  |    |  egilmore +----------+--------------+                           |  
  |    |           | eric     | eg@ds.com    |                           |  
  |    +-----------+----------+--------------+                           |
  |                                                                      |  
  +----------------------------------------------------------------------+  
  ```

- Dynamic 

  ```
  +----------------------------------------------------------------------+  
  |    row keys     columns ...                                          |  
  |    +-----------+----------+--------------+-------------+--------+    |  
  |    |           | dhutch   | egilmore     |  datstax    | mzcass |    |  
  |    |  jbellis  +----------+--------------+-------------+--------+    |  
  |    |           |          |              |             |        |    |  
  |    +-----------+----------+--------------+-------------+--------+    |
  |    |           | egilmore |                                          |  
  |    |  dhutch   +----------+                                          |  
  |    |           |          |                                          |  
  |    +-----------+----------+--------------+                           |  
  |    |           | datstax  | mzcass       |                           |  
  |    |  egilmore +----------+--------------+                           |  
  |    |           |          |              |                           |  
  |    +-----------+----------+--------------+                           |
  |                                                                      |  
  +----------------------------------------------------------------------+  
  ```

#### Replication Strategies

- **Simple Strategy** – Use this for a single data center. It places the first replica on a node determined by the partitioner. Does not consider topology.

- **NetworkTopologyStrategy**  - If you plan to have your cluster span across multiple data centers. Specifies how many replicas you want in each data center.

#### Scheme Comparison

- blog relational database

  ```
          +------------------------------------+
          |    users table                     |    blog table  
      +-----+------+-------+     +---------+-----+------------+-----+  
   +---| uid | name | state |     | blog_id | uid | blog_entry | cid |---+
   |   +-----+------+-------+     +---------+-----+------------+-----+   | 
   |   |  1  | usrA | TX    |     | 101     |  1  | Today..... |  3  |   |
   |   +-----+------+-------+     +---------+-----+------------+-----+   | 
   |   |  2  | usrB | CA    |     | 102     |  2  | Yestoday.. |  2  |   |
   |   +-----+------+-------+     +---------+-----+------------+-----+   | 
   |   |  3  | usrC | NULL  |     | 103     |  1  | Last year. |  3  |   |
   |   +-----+------+-------+     +---------+-----+------------+-----+   |
   |                                                                     |
   |                                                                     |
   |      subscriber table                       category table          |
   |   +------------+---------+--------+     +-----------------+-----+   |
   +---| subscriber | blogger | row_id |     | category        | cid |---+
        +------------+---------+--------+     +-----------------+-----+  
        |     1      |    2    |   1    |     | sports          |  1  |
        +------------+---------+--------+     +-----------------+-----+  
        |     2      |    1    |   2    |     | fasion          |  2  |
        +------------+---------+--------+     +-----------------+-----+    
        |     1      |    3    |   3    |     | technology      |  3  |
        +------------+---------+--------+     +-----------------+-----+    
  ```

- blog keyspace

  ```
         users                                 blog entries
      +-----------+----------+-------+      +---------+-------+----------+----------+
      |           | name     | state |      |         | body  | user     | category |
      |  jbellis  +----------+-------+      + 92dbeb5 +-------+----------+----------+
      |           | jonathan | TX    |      |         | This. | jbellis  | tech     |
      +-----------+----------+-------+      +---------+-------+----------+----------+
      |           | name     | state |      |         | body  | user     | category |
      |  dhutch   +----------+-------+      + d418a66 +-------+----------+----------+
      |           | daria    | CA    |      |         | That. | dhutch   | fasion   |
      +-----------+----------+-------+      +---------+-------+----------+----------+
      |           | name     |              |         | body  | user     | category |
      |  egilmore +----------+              + 6a0b483 +-------+----------+----------+
      |           | eric     |              |         | Waht. | egilmore | sports   |
      +-----------+----------+              +---------+-------+----------+----------+


           subscribes_to                              subscribers_of
      +-----------+----------+----------+      +----------+----------+----------+
      | jbellis   | dhutch   | egilmore |      | jbellis  | dhutch   | egilmore |
      +-----------+----------+----------+      +----------+----------+----------+
      | dhutch    | jbellis  |          |      | dhutch   | egilmore | jbellis  | 
      +-----------+----------+----------+      +----------+----------+----------+
      | egilmore  | jbellis  | dhutch   |      | egilmore | jbellis  | 
      +-----------+----------+----------+      +----------+----------+


           time_ordered_blogs_by_user
      +-----------+---------------------+
      |           | 1289847840615       |
      | jbellis   +---------------------|
      |           | 92dbeb5             |
      +-----------+---------------------+
      |           | 1289847840615       |
      | dhutch    +---------------------|
      |           | d418a66             |
      +-----------+---------------------+
      |           | 1289847844275       |
      | egilmore  +---------------------|
      |           | 6a0b483             |
      +-----------+---------------------+

  ```

### Relational Database Comparison
#### Relational Databases
- Relational databases have been around for 40+ years and will always have a place in technology. There are many situations where a relational database is the best choice
- NoSQL databases are NOT going to replace relational databases in all areas

#### Advantages of NoSQL
- Handles Big Data Much Better Than RDBMS
- Cheaper Hardware & Software
- Easier Scaling
- Much More Flexible (Relatively Schema-Free)
- Map and Reduce Capability
- Less Management

#### Advantages of RDBMS
- Better For Complex Data
- Better Support 
- Better For “Relational” or “Object Orientated” Data
- Been Around Longer
- Better Data Analytics

#### Scale-Up vs. Scale-Out
- **Scale-Up Architecture (Relational)** – Storage is confined to a single form-factor which needs more resources to scale (CPU, Memory, etc) to a single node. 

- **Scale-Out Architecture (NoSQL)** -  The total amount of disk space can be easily expanded as needed. When a storage array reaches it’s max, another will pick it up where the last left off. This makes scaling significantly easier and less expensive. 

#### RDBMS & Big Data
Problems can arise when relational databases without enough hardware try and process and query the huge amounts of data that some of todays applications create

- SQL Queries can take a huge amount of time with large data volume
- Data can be inconsistent
- Require expensive proprietary hardware

#### Things To Consider
When choosing a system/database for your projects or company, there are many things to factor in…

- Complexity
- Type of Data
- Budget
- Amount of Data
- Traffic
- Programming Languages

#### Both Have Their Places
Basically, it comes down to what type of application or data structure you need. NoSQL databases are better with handling huge amounts of data with easy scaling, while relational databases are better with more complex data and queries.

### How It Works
#### The “Write” Process
- Logs data to the commit log
- Writes data to the memtable
- Flushes data from the memtable
- Stores data on disk in SSTables
- Compaction

#### The “Write” Process

```
                                         memtable
+--------------+                    +-------+-------+-------+-------+
|              |                    |       |       |       |       |
|  Commit Log  |------------------->+-------+-------+-------+-------+
|              |                    |       |       |       |       |
+------.-------+                    +-------+-------+-------+-------+
      /|\                           |       |       |       |       |
       |                            +-------+-------+-------+-------+
       |                                            |      
       |                                            |
       |                              +-------------+-------------+
       |                              |             |             |
       |                             \|/           \|/           \|/
+------+-------+                  +---*---+     +---*---+     +---*---+     
|              |                  |       |     |       |     |       |
|    Write     |                  |       |     |       |     |       |
|              |                  |       |     |       |     |       |
+--------------+                  +-------+     +-------+     +-------+
                                   SSTables      SSTables      SSTables 
```

#### The Commit Log
- First place data writes to on disk
- Writes are “durable” even after a power failure
- Append Only

#### Writing To The Memtable
- Per-ColumnFamily structure
- “Write-back” cache of data partitions that are looked up by key
- Stores writes until reaching a limit, and is then flushed
- If node is down, the data will simply be sent to the next one

#### Flushing The Memtable
- When the Memtable is full, it gets “flushed”
- Process of turning a Memtable into an SSTable
- Can be triggered manually (nodetool)
- Sorted by key and written out sequentially, which make writing very fast
- Once flushed, SSTables are immutable

#### Compaction
- Process of merging multiple old SSTable files into a new one
- Once finished, old SSTable files will be deleted
- Compaction merges keys, creates indexes, combines columns and more

#### Deleting Data
- Cassandra does not delete as SSTables are immutable
- Cassandra marks the data with a “**Tombstone**” which is a marker in a row that indicates that a column was deleted

#### The “Read” Process
- Reading data is done in parallel across all nodes in a cluster
- If the node with the requested data is down then the data will be read from the node which holds a replica of the data

### Work with Apache Hadoop
#### What is Hadoop?
Open source software framework for distributed storage and distributed processing of huge amounts of data on clusters of commodity hardware

#### Quick History
- Created in 2005 by Doug Cutting & Mike Cafarella
- Named after Cutting’s son’s toy elephant
- Framework written in Java, C and shell scripts
- MapReduce & HDFS originally derived from Google’s MapReduce & GFS

#### How Does It Work?
- Breaks data into “**pieces**” and assigns each piece to a specific cluster node for analysis
- The data does not need to be uniform as each piece is being handled by a separate process

#### Core Hadoop Modules
- Hadoop Common
- HDFS
- Hadoop YARN
- Hadoop MapReduce

#### Hadoop Ecosystem
Includes all of the additional software packages that can install on top or along side of Hadoop

- Apache Pig
- Apache Hive
- Apache Hbase
- Apache Spark

```
+--------+-----------+-------+-----+--------+-------------+------+-------+
|        |           |       |     |        |             |      |       |
|  Sqoop |           | Oozie | Pig | Mahout | RConnectors | Hive |       |
|        |           |       |     |        |             |      | HBASE |
+--------+ Zookeeper +-------+-----+--------+-------------+------+       |
|        |           |         YARN Map Reduce V2                |       |
|  Flume |           +-------------------------------------------+-------+
|        |           |                  HDFS                             |               
+--------+-----------+---------------------------------------------------+ 
```

#### Apache Pig
A platform for analyzing large data sets

- Ease of Programming
- Optimization
- Extensibility

#### Apache Hive
Data warehouse infrastructure built on top of Hadoop for providing the following

- Data summarization
- Analytics
- Querying (HiveQL)

#### YARN

- **Yet Another Resource Negotiator**
- Packages resource management to be used by new engines
- Manages CPU & Memory (More resources  planned)
- Streamlines MapReduce to process data
- Allows for running multiple apps in Hadoop

#### About HDFS

- **Hadoop Distributed File System**
- Scalable, portable file-system written in Java for the Hadoop framework
- Uses TCP/IP sockets for communication
- Stores large files across multiple machines
- Reliability comes from replication

#### Scaling

- Hadoop can be easily scaled from a single server to thousands of machines
- Each machine offers local computation and storage
- Enables businesses to run applications on thousands of nodes

#### Speed

- Distributed filesystem that maps data wherever it is located in a cluster
- Processing tools are on the same servers as data
- Can efficiently process TBs of data in minutes

#### Hadoop-Cassandra Integration

- Added back in Cassandra 0.6
- Began with MapReduce Support
- Support for Apache Pig and Hive
- Implements the same interface as HDFS
- DataStax Enterprise provides a simplified way to use Hadoop

#### Hadoop-Cassandra Advantages

- Preserves Data Locality
- Use DC1 for transactional and DC2 for analytics
- Replication between data centers is automatic and simplified
- Fault tolerance
- Analytics
- MapReduce Implementation

#### Disadvantages

- Not a good solution for organizations with relatively little data with intense analysis needs
- Significant learning curve building and operating clusters


## Getting Started

### Available Software

#### Compatible Operating Systems

- GNU/Linux
- Microsoft Windows
- Mac OSX

#### Prerequisites & Requirements 
- Requires the most stable version of Java 7
- 4GB+ memory is recommended for production environment

#### Cassandra Server

- Apache Cassandra Core Server
- Nodetool Admin Command Line Interface
- CQLSH and Cassandra-cli Development Shell

Apache provides binary tarballs and Debian packages 

```
http://cassandra.apache.org/download/
```

#### DataStax Community Distribution
DataStax Community Edition is a free software package that offers… 

- Apache Cassandra Core Server
- Nodetool Admin Command Line Interface
- CQLSH and Cassandra-cli Development Shell
- Windows Installer & Mac OS X Binary
- OpsCenter Community Version
- Sample Database & Application
- CQL Utility

#### DataStax Enterprise Distribution
DataStax Enterprise Edition is a premium software package that offers… 

- All that Community Offers
- **OpsCenter** Enterprise Version
- **Apache Hadoop*** (With MapReduce, Hive & Pig)
- Enterprise Search
- Premium Support
- Advanced Security Features
- Workload Management Benefits

#### OpsCenter
- Simplified Data Management
- Easy To Use Visual Interface
- Centralized Dashboard
- Easy Installation
- Real-Time Analytics
- Multiple Data Center Support
- Automated Management
- Rebalance & Repair Clusters
- Alerts & Notifications

#### Available Client Drivers
There are client drivers available for the following languages…

- Java
- Python
- Ruby
- C# / .NET
- Go
- Node.js
- Clojure
- C++

### Installing Cassandra in Linux

#### Prerequisites

- The latest version of Java 8, either the Oracle Java Standard Edition 8 or OpenJDK 8. To verify that you have the correct version of java installed, type java -version.
- For using cqlsh, the latest version of Python 2.7. To verify that you have the correct version of Python installed, type python --version.

#### Installation from binary tarball files

1. Download the latest stable release from the Apache Cassandra downloads website.
1. Untar the file somewhere, for example:
   
  ```
  $ tar -xvf apache-cassandra-3.9-bin.tar.gz cassandra
  ```

1. Optionally add apache-cassandra-3.9\bin to your path.
1. Start Cassandra in the foreground by invoking `bin/cassandra -f` from the command line. Press “Control-C” to stop Cassandra. Start Cassandra in the background by invoking `bin/cassandra` from the command line. Invoke `kill pid` or `pkill -f CassandraDaemon` to stop Cassandra, where pid is the Cassandra process id, which you can find for example by invoking `pgrep -f CassandraDaemon`.
1. Verify that Cassandra is running by invoking `bin/nodetool status` from the command line.
1. Configuration files are located in the `conf` sub-directory.
1. Since Cassandra 2.1, log and data directories are located in the `logs` and `data` sub-directories respectively. Older versions defaulted to `/var/log/cassandra` and `/var/lib/cassandra`. Due to this, it is necessary to either start Cassandra with root privileges or change `conf/cassandra.yaml` to use directories owned by the current user.

### DataStax Windows Installer

#### Use DataStax Community
DataStax Distribution of Apache Cassandra is available in Linux rpm, deb, and tar packages, a Windows MSI installer, and a Mac OS X binary.

```
http://www.planetcassandra.org/cassandra/
```

### Cassandra Query Language CQL

#### CQL Overview

##### Defining Keyspaces in CQL

```sql
CREATE KEYSPACE people
  WITH REPLICATION = { 'class' : 'SimpleStrategy', 'replication_factor' : 3 };

CREATE KEYSPACE people 
WITH REPLICATION = {'class' : 'NetworkTopologyStrategy', 'dc1' : 3, 'dc2' : 2};
```

##### Compound Keys

- A compound primary key includes the partition key, which determines on which node data is stored, and one or more additional columns that determine clustering.

- You need to know which fields you want to be able to sort and order by before you create the data model. 

##### Creating Compound Keys

 To create a compound primary key, use the keywords, PRIMARY KEY, followed by the comma-separated list of column names enclosed in parentheses.


```sql
CREATE TABLE emp (
  empID int,
  deptID int,
  first_name varchar,
  last_name varchar,
  PRIMARY KEY (empID, deptID)
);
```

##### UUID’s

- Universal Unique ID is a field type that is used to avoid collisions in column names. 

- 32 hex digits, 0-9 or a-f, which are case-insensitive, separated by dashes, -, after the 8th, 12th, 16th, and 20th digits. For example: 01234567-0123-0123-0123-0123456789ab

#### TIMEUUID’s

- Time Universal Unique ID is a field type that is used to avoid collisions in column names. 

- timeuuidUses the time in 100 nanosecond intervals since 00:00:00.00 UTC (60 bits), a clock sequence number for prevention of duplicates (14 bits), plus the IEEE 801 MAC address (48 bits) to generate a unique identifier. For example: d2177dd0-eaa2-11de-a572-001b779c76e3

- Some functions that you can use to insert timeUUIDs are “now()”, “dateOf()” and “minTimeuuid()/maxTimeuuid”

#### Selecting Data

```sql
SELECT * FROM users;

SELECT COUNT(*) FROM users;

SELECT * FROM users LIMIT 25;

SELECT * FROM users WHERE city = ‘Boston’   (city must be defined as a primary key or index)

CREATE TABLE users (
	id uuid,
	first_name varchar,
	last_name varchar,
	age int,
	city varchar,
PRIMARY KEY (id, city, age)
);
```

#### Inserting Data

```sql
INSERT INTO users (id, first_name, last_name, age, city)
VALUES (now(), ‘John’, ‘Doe’, ‘33’, ‘Seattle’)


INSERT INTO users (id, first_name, last_name, emails)
  VALUES('frodo', 'Frodo', 'Baggins', {'f@baggins.com', 'baggins@gmail.com'});
```

NOTES:

- If column exists, it is updated
- You can qualify table names by keyspace

#### Updating Data

```sql
UPDATE users SET age = 34 WHERE id = cfd66ccc-d857-4e90-b1e5-df98a3d40cd6

UPDATE users SET age = 34, city = ‘Portland’ WHERE id = cfd66ccc-d857-4e90-b1e5-df98a3d40cd6

UPDATE users
  SET todo =
  { '2012-9-24' : 'enter mordor',
  '2012-10-2 12:00' : 'throw ring into mount doom' }
  WHERE user_id = 'frodo';
```

#### Deleting Data

```sql
DELETE email, phone
 FROM users
WHERE user_name = 'jsmith';

DELETE todo ['2012-9-24'] FROM users WHERE id = 'frodo';
```

#### Altering Tables

```sql
# Change Type
ALTER TABLE users ALTER age TYPE int

# Add Column
ALTER TABLE users ADD state varchar;

# Drop Column
ALTER TABLE users DROP city
```


