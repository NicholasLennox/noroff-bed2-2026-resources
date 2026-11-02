# Azure Data Lake and Data Factory

> In this lesson you will compare Azure Blob Storage with Azure Data Lake Storage, and organise a data lake into raw, cleaned and curated zones. You will then use Azure Data Factory to build a pipeline that extracts data into the lake, cleans it, and loads it into a data warehouse.
>
> New terms get a plain-English version in brackets.

**By the end of this lesson you should be able to:**

1. **Contrast** Azure Blob Storage with Azure Data Lake Storage Gen2.
2. **Differentiate between** schema-on-read and schema-on-write.
3. **Describe** how raw, cleaned and curated zones organise the data in a lake.
4. **Describe** the components that make up an Azure Data Factory pipeline.
5. **Use** a copy activity to load raw data into a data lake.
6. **Use** a mapping data flow to clean data and write it to a sink.
7. **Construct** a pipeline that runs its activities in order, each one on the success of the last.

## Contents

1. [The lake in the chain](#1-the-lake-in-the-chain)
   - [1.1 Between the sources and the warehouse](#11-between-the-sources-and-the-warehouse)
   - [1.2 Schema-on-read and schema-on-write](#12-schema-on-read-and-schema-on-write)
2. [Storing files in Azure](#2-storing-files-in-azure)
   - [2.1 Blob Storage](#21-blob-storage)
   - [2.2 Data Lake Storage Gen2](#22-data-lake-storage-gen2)
   - [2.3 Zones in the lake](#23-zones-in-the-lake)
3. [Azure Data Factory](#3-azure-data-factory)
   - [3.1 An orchestrator](#31-an-orchestrator)
   - [3.2 Where the data is](#32-where-the-data-is)
   - [3.3 What happens to it](#33-what-happens-to-it)
4. [Building the customer pipeline](#4-building-the-customer-pipeline)
   - [4.1 The data and the storage](#41-the-data-and-the-storage)
   - [4.2 Linked services](#42-linked-services)
   - [4.3 Extract: copy into the raw zone](#43-extract-copy-into-the-raw-zone)
   - [4.4 Clean: a data flow into the cleaned zone](#44-clean-a-data-flow-into-the-cleaned-zone)
   - [4.5 Load: a data flow into the warehouse](#45-load-a-data-flow-into-the-warehouse)
   - [4.6 Chaining and running the pipeline](#46-chaining-and-running-the-pipeline)
5. [What the pipeline didn't clean](#5-what-the-pipeline-didnt-clean)
6. [What you learned](#6-what-you-learned)
7. [Sources](#7-sources)

## 1. The lake in the chain

### 1.1 Between the sources and the warehouse

Recall the chain a business's data travels along: source systems, then the warehouse, then the BI tools that report on it. Recall ELT as well. The data is extracted from the sources and loaded somewhere cheap first, in its original state, and the transforming happens from there, without touching the source systems again.

That cheap place is the **data lake**, and it sits between the sources and the warehouse. Sources send it whatever they produce: CSV exports, JSON, Parquet *[a file format that stores a table column by column, which makes it compact and fast to analyse]*, and even images.

![Board titled Azure Data Factory and Lakes. Sources, with CSV, JSON, Parquet and images under them, lead to a data lake marked Azure Storage, then a warehouse, then BI. Azure Data Factory, marked ETL, sits on the links between them. Below, Azure Storage: blob storage is object storage, a bucket to put all data in, cheap, simple, almost limitless, and great for raw data. Blobs live in containers, a folder, with sales/2026/jan.csv as an example: the file name is the namespace, a flat hierarchy, so to rename the sales folder you rename everything inside. On the right, ETL vs ELT: Spark, Databricks, and Hadoop with MapReduce, splitting a table across nodes that each clean, aggregate and write](boards/01-lakes-in-the-chain-and-blob-storage.jpeg)

Microsoft's tool for moving data along this chain is **Azure Data Factory**, and it does the extracting, the loading, and much of the transforming between the lake and the warehouse.

The lake and the warehouse keep different things:

- **The data lake keeps everything**, in the form it arrived in.
- **The warehouse holds a polished subset**, the part that has been cleaned and shaped for reporting, and that's the part Power BI reads.

[Back to contents](#contents)

### 1.2 Schema-on-read and schema-on-write

A warehouse table has a schema before a single row goes in: column names, types, keys. Every row has to fit that schema to be loaded, so the decision about what the data looks like is made before loading.

> That's called **schema-on-write** *[the structure is decided before the data is written]*. Data warehouses, and ordinary relational databases, work this way.

A lake doesn't ask. A file goes in as it came from the source, and nobody decides what its columns mean until something reads it. The same file can be read with one schema by one tool and a different schema by another.

> That's called **schema-on-read** *[the structure is decided after loading, when the data is read]*.

So a lake can take data before anyone knows what it will be used for, and a warehouse can promise that every row in it fits.

[Back to contents](#contents)

## 2. Storing files in Azure

### 2.1 Blob Storage

Azure stores files in a **storage account**. Its most basic service is **Blob Storage**, and Microsoft's [Introduction to Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction) calls it "Microsoft's object storage solution for the cloud", "optimized for storing massive amounts of unstructured data". Recall **object storage**: it keeps whole files as objects, and doesn't care what's in them. Each file is a **blob** *[binary large object, a file stored as one object]*.

Blob Storage is cheap, simple and close to limitless, which makes it a good place for raw data.

Blobs live in **containers**. The same page says a container "organizes a set of blobs, similar to a directory in a file system". A container looks like a folder, but inside it there are no real folders. A blob called `sales/2026/jan.csv` is one object whose name happens to contain slashes. The portal draws `sales` and `2026` as folders, but they're only parts of the file name.

So the file name is the whole address. Every blob sits at one level inside its container, and the slashes only make it look nested.

> That's called a **flat namespace** *[every object sits at one level, and its name is its whole address]*.

A flat namespace has a cost. To rename the `sales` "folder", you have to rename every blob whose name starts with `sales/`, one by one, because there's no folder to rename. With a few files that's fine. With millions, it's a long job.

[Back to contents](#contents)

### 2.2 Data Lake Storage Gen2

**Azure Data Lake Storage Gen2** fixes that. It isn't a separate product. According to the [Azure Data Lake Storage overview](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction), it's "a set of capabilities dedicated to big data analytics, built on Azure Blob Storage", and you switch it on with one setting on the storage account: **hierarchical namespace**.

![Board titled Azure blob vs Lake. Data Lake Gen2 is blob storage plus a real file system, with an option called hierarchical namespace: a folder tree where you rename just the folder, with access control on a folder level, optimised and working well with big data analytics such as Spark, Databricks and Synapse. A data lake stores data in a raw form, the original form, how it comes from the source, and decides the schema later: schema-on-read, decided after loading. Data warehouses and normal databases use schema-on-write, decided before loading. Organise data into zones: raw (bronze) exactly as extracted, cleaned (silver) with fixed types, duplicates removed and standardised columns, curated (gold) integrated, business ready and loaded into the warehouse. ELT: the T doesn't happen in the pipeline, copy and transform locally. The data lake keeps everything, the warehouse holds a polished subset used for reporting, then Power BI. Top right: source, ADF clean, SQL, Power BI transform, reports with measures](boards/02-data-lake-gen2-and-zones.jpeg)

With a **hierarchical namespace**, folders are real. Microsoft's page on the [hierarchical namespace](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-namespace) explains what that changes: without it, "applications must process potentially millions of individual blobs to achieve directory-level tasks", while with it, renaming or deleting a folder is done "by updating a single entry (the parent directory)". You rename just the folder, and everything inside it moves with it.

Real folders bring two more things:

- **Access control on a folder.** You can give a person or a service permissions on one folder and everything in it, and the overview says you can "set permissions at the directory or file level".
- **Big data tools work with it.** Spark, Databricks and Synapse all read and write the lake as though it were a file system.

The two storage accounts used in this lesson differ in just that one setting. The overview page of the plain Blob Storage account says **Hierarchical namespace: Disabled** under **Blob service**:

![Overview page of the storage account noroffdemoblob. Account kind StorageV2 (general purpose v2), Standard performance, locally redundant storage. Under Properties, Blob service, Hierarchical namespace is Disabled](screenshots/01-blob-account-overview.png)

The lake account says **Enabled**, and the heading over it has become **Data Lake Storage**:

![Overview page of the storage account noroffdemolake. Account kind StorageV2 (general purpose v2), Standard performance, locally redundant storage. Under Properties, Data Lake Storage, Hierarchical namespace is Enabled](screenshots/03-lake-account-overview.png)

The setting is chosen when the account is created, under **Advanced**. Microsoft warns that once it's on, "you can't revert it back to a flat namespace".

> Data Lake Storage Gen2 is Blob Storage with real folders.

[Back to contents](#contents)

### 2.3 Zones in the lake

Recall what happens to a lake where data is dumped with no order: it becomes a **data swamp**, where nobody can find a file or trust it. Real folders don't stop that on their own. What does is deciding where each kind of data goes.

The usual way is to split the lake into **zones** by how far the data has been cleaned:

| Zone | Also called | What's in it |
|---|---|---|
| **Raw** | Bronze | The data exactly as it was extracted |
| **Cleaned** | Silver | Types fixed, duplicates removed, columns standardised |
| **Curated** | Gold | Integrated and business ready, and loaded into the warehouse |

Data only moves one way, from raw to cleaned to curated, and the raw zone is never changed. If a cleaning rule turns out to be wrong, you fix the rule and run it again over the raw data, which is still there exactly as it arrived.

The bronze, silver and gold names come from the **medallion architecture**. Databricks, which uses the term, describes it in [What is the medallion lakehouse architecture?](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion) as "a series of data layers that denote the quality of data stored in the lakehouse", with "bronze (raw), silver (validated), and gold (enriched)".

In the lake account, each zone is a container. The fourth container, `$logs`, is one Azure creates for the account's own logs:

![The Containers page of the storage account noroffdemolake, showing four containers: $logs, cleaned, curated and raw, all with Private access](screenshots/04-lake-containers.png)

This is also where ELT does its transforming. The transform doesn't happen on the way from the source to the lake, the way it does in ETL. The raw data is copied into the lake first, and the transform runs there, reading from one zone and writing to the next. For large data, that work is done by engines such as Spark and Databricks, and Hadoop's MapReduce before them, which split the data across many machines *[called nodes]*, let each one clean and aggregate its own part, and write the results back.

[Back to contents](#contents)

## 3. Azure Data Factory

### 3.1 An orchestrator

**Azure Data Factory**, or **ADF**, is a cloud service for building, scheduling and monitoring **data pipelines** *[a series of steps that move data from where it is to where it's needed, changing it on the way]*. Microsoft's [Introduction to Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction) calls it "a managed cloud service that's built for these complex hybrid extract-transform-load (ETL), extract-load-transform (ELT), and data integration projects".

![Board titled Azure Data Factory. A cloud service for building, scheduling and monitoring data pipelines. Mostly an orchestrator, with little to no code: it decides what to run, in what order, and what happens after, for example copy data, then clean data, then load data. ADF components (1/2): linked services answer where is the data, such as blob storage, a data lake, a SQL database, 90 and more. Datasets point to specific data in a linked service, such as a 07-07-2023 CSV file as delimited text, to read data](boards/03-adf-components-1.jpeg)

ADF is mostly an **orchestrator** *[a service that runs other jobs and coordinates them]*. It decides:

- what to run,
- in what order,
- and what happens after each step.

For the pipeline in this lesson, that's copy the data, then clean it, then load it.

ADF is also little to no code. You build almost everything by dragging boxes onto a canvas and filling in forms, in a web app called **Azure Data Factory Studio**. That makes it quick to start, but there are a lot of forms, and the names on them take some getting used to.

Microsoft now also offers Data Factory inside Microsoft Fabric, which its docs call "the next generation of Azure Data Factory". Recall that Fabric puts the ETL, the warehouse and Power BI on one platform. The ideas in this lesson are the same in both.

[Back to contents](#contents)

### 3.2 Where the data is

Two components describe the data a pipeline works with.

**A linked service** answers *where is the data?* It holds the connection to a data store: Blob Storage, a data lake, a SQL database, or any of more than 90 others. Microsoft's page on [datasets and linked services](https://learn.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services) says "linked services are much like connection strings, which define the connection information needed for the service to connect to external resources". Recall the connection string you used to connect VS Code to Azure SQL Database. A linked service is the same idea, saved inside ADF under a name.

**A dataset** points to specific data inside a linked service: one file, one folder, or one table. A CSV file in a container is a dataset of type **DelimitedText** *[text where the values are separated by a character, such as a comma]*. The same page puts the two side by side: "the dataset represents the structure of the data within the linked data stores, and the linked service defines the connection to the data source."

A dataset is saved under a name, like a linked service. Microsoft calls it "a reusable/referenceable entity", so once you've made one, any pipeline in the factory can use it, as an input in one place and as an output in another. The pipeline in this lesson does exactly that with its cleaned file.

[Back to contents](#contents)

### 3.3 What happens to it

The other components describe the work.

![Board titled Azure Data Factory, ADF components (2/2). Activities are one step of work, such as copy data, or a data flow to clean data. A pipeline is a group of activities in the order they need to happen, plus logic to decide what happens, for example load customers. An integrated runtime is the compute that does the work: it reads the schema, which leads to schema drift, transforms the data, and loads the data to our sink, the output data, while the input data is the source. Triggers are what starts the pipeline: scheduled, such as Sunday 2am, or an event, such as a new file uploaded in a specific lake folder](boards/04-adf-components-2.jpeg)

**An activity** is one step of work. Two kinds matter here:

- A **copy activity** copies data from one data store to another, without changing it.
- A **data flow** activity runs a **mapping data flow** *[a visual graph of transformation steps, built in ADF and run on Spark]*, which is how ADF cleans data.

Every step reads from a **source** *[the input data]* and writes to a **sink** *[the output data, where the step puts its result]*. Both are usually datasets.

**A pipeline** is a group of activities in the order they need to happen, plus the logic that decides what happens next. Microsoft calls it "a logical grouping of activities that performs a unit of work". The pipeline in this lesson loads customers.

**The integration runtime** is the compute that does the work. It reads the data and its schema, transforms the data, and loads it into the sink. In Microsoft's words, it "provides the bridge between the activity and linked Services". You don't have to set one up to start with: ADF provides a default Azure integration runtime, called `AutoResolveIntegrationRuntime`.

Reading the schema raises a problem. Sources change: a column gets added or renamed, or a type changes. The [schema drift](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-schema-drift) page says that's "the case where your sources often change metadata", and that "typical ETL patterns fail when incoming columns and fields change". A data flow has an **Allow schema drift** option that lets columns it wasn't told about pass through to the sink instead of breaking it.

**A trigger** is what starts a pipeline. According to [Pipeline execution and triggers](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers), there are two main kinds:

- A **schedule trigger** runs the pipeline on a timetable, such as every Sunday at 2am.
- An **event-based trigger** runs it when something happens, such as a new file being uploaded to a particular folder in the lake.

You can also start a pipeline by hand, which is what you do while building it.

Put together, a pipeline is built like this:

```text
Trigger            starts the pipeline
Pipeline           runs its activities in order
  Activity         one step: a copy, or a data flow
    Source         a dataset  -> points into a linked service
    Sink           a dataset  -> points into a linked service
Integration runtime  the compute every activity runs on
```

[Back to contents](#contents)

## 4. Building the customer pipeline

### 4.1 The data and the storage

The data is a CSV export of a streaming service's subscribers. Here are its header and first nine rows:

```csv
User ID,Subscription Type,Monthly Revenue,Join Date,Last Payment Date,Country,Age,Gender,Device,Plan Duration,LastModifiedDate
1,Basic,10,15-01-22,10/6/2023,United States,28,Male,Smartphone,1 Month,29/06/2023
2,Premium,15,5/9/2021,22-06-23,Canada,36,Female,Tablet,1 Month,29/06/2023
3,Standard,12,28-02-23,27-06-23,United Kingdom,42,Male,Smart TV,1 Month,29/06/2023
4,Standard,12,10/7/2022,26-06-23,Australia,51,Female,Laptop,1 Month,29/06/2023
5,Basic,10,1/5/2023,28-06-23,Germany,33,Male,Smartphone,1 Month,29/06/2023
6,Premium,15,18-03-22,27-06-23,France,29,Female,Smart TV,1 Month,29/06/2023
7,Standard,12,9/12/2021,25-06-23,Brazil,46,Male,Tablet,1 Month,29/06/2023
8,Basic,10,2/4/2023,24-06-23,Mexico,39,Female,Laptop,1 Month,29/06/2023
9,,12,20-10-22,23-06-23,Spain,37,Male,Smartphone,1 Month,30/06/2023
```

Two problems are visible straight away. Customer 9 has no subscription type. And the dates come in two formats: `15-01-22` with dashes and a two-digit year, and `10/6/2023` with slashes and a four-digit year, mixed in the same column.

The file plays the part of an export from a source system. It's uploaded to a container called `customer-data` in the Blob Storage account:

![The customer-data container in Blob Storage, holding one blob: 07-07-2023 - with null values(in).csv](screenshots/02-blob-container.png)

The pipeline has three steps, one for each zone:

1. **Extract.** A copy activity copies the file from Blob Storage into the `raw` container in the lake, unchanged.
2. **Clean.** A data flow reads the raw file, cleans it, and writes a new CSV file into the `cleaned` container.
3. **Load.** A second data flow reads the cleaned file and writes it into a table in Azure SQL Database.

The SQL database is `sales-dw`, the Azure SQL database that holds the sales warehouse Power BI reports on. Customer subscriptions have nothing to do with the sales warehouse. The table goes there only because a second Azure SQL database would cost money, and one database can hold both.

[Back to contents](#contents)

### 4.2 Linked services

The pipeline touches three data stores, so it needs three linked services. In ADF Studio they're under **Manage**, then **Linked services**, then **+ New**. You pick the type of store, then choose the subscription and the account or server, and test the connection.

![The Linked services page in ADF Studio, showing three: BlobStorage of type Azure Blob Storage, DataWarehouse of type Azure SQL Database, and LakeStorage of type Azure Data Lake Storage Gen2](screenshots/05-linked-services.png)

- **BlobStorage** connects to the Blob Storage account, where the source file is.
- **LakeStorage** connects to the lake account. Notice its type is **Azure Data Lake Storage Gen2**, not Azure Blob Storage, because the account has a hierarchical namespace.
- **DataWarehouse** connects to `sales-dw`. Recall that Azure SQL Database blocks everyone until a firewall rule lets them in. **Allow Azure services and resources to access this server** is already on for `sales-dw`, because Power BI needed it too, and the same rule lets ADF in.

[Back to contents](#contents)

### 4.3 Extract: copy into the raw zone

Everything you build lives under **Author**, the pencil icon, and the **+** at the top of its list makes a new pipeline, data flow or dataset.

Create a pipeline called `CustomerETL`. From the **Activities** pane, under **Move and transform**, drag a **Copy data** activity onto the canvas and name it `ExtractCustomer2023`. A copy activity has two tabs that matter:

- **Source**: a new DelimitedText dataset on the `BlobStorage` linked service, pointing at the CSV file in `customer-data`.
- **Sink**: a new DelimitedText dataset on the `LakeStorage` linked service, pointing at the `raw` container.

The copy changes nothing. The raw zone holds the file exactly as extracted, missing subscription type and mixed dates included, because that's what the raw zone is for.

[Back to contents](#contents)

### 4.4 Clean: a data flow into the cleaned zone

Cleaning needs a data flow. A data flow is built separately from the pipeline, in its own editor, and then a **Data flow** activity in the pipeline runs it. Create the data flow with **+**, then **Data flow**, and name it `CleanCustomers`.

A data flow is a row of boxes, read left to right. Each box is a **transformation** *[one step that changes the data passing through it]*, and the **+** after a box adds the next one. `CleanCustomers` has four:

![The CleanCustomers data flow: a source called CustomerRaw, importing data from RawCustomer, then select1, which renames the columns, then a derived column called CleanSubscriptonType described as null to unknown, then a sink called CleanedCustomer with 9 columns. The sink's Settings tab is open: File name option is Output to single file, the file name is cleaned_0707_2023.csv, and a banner warns that the sink has Single partition set in Optimize, which makes the data flow take longer](screenshots/06-clean-data-flow-sink.png)

**1. Source: `CustomerRaw`.** Select **Add Source**, and pick the dataset for the raw file, `RawCustomer`. The data flow reads its columns from the dataset.

**2. Select: `select1`.** A **select** transformation chooses which columns carry on, and can rename them. It keeps nine of the eleven columns, leaving out `Monthly Revenue` and `LastModifiedDate`.

**3. Derived column: `CleanSubscriptonType`.** A **derived column** transformation works out a column's value from an expression. Recall that the missing subscription type for customer 9 is a completeness problem. An empty field in a CSV file is read as null, so the expression replaces null with `unknown`:

```text
iifNull({Subscription Type}, 'unknown')
```

`iifNull` returns the first of its arguments that isn't null. The curly braces are needed because the column name has a space in it.

**4. Sink: `CleanedCustomer`.** The sink writes the cleaned rows to a CSV file in the `cleaned` container, at `cleaned/customer/2023/`. On the sink's **Settings** tab, **File name option** is set to **Output to single file**, with the name `cleaned_0707_2023.csv`.

That setting needs a word of explanation. A data flow runs on Spark, and Spark splits the data across machines, so by default it writes one file per part, with names you don't choose. **Output to single file** makes it gather everything into one named file. That means running on a **single partition** *[one machine handling all of the data]*, which is slower, and ADF warns you about it in the blue banner. For a small file, one predictable name is worth more than the speed, because the next step has to find it.

[Back to contents](#contents)

### 4.5 Load: a data flow into the warehouse

The load step is a second data flow, `LoadCustomers`, with two boxes: a source that reads the cleaned file, and a sink that writes to SQL.

**The source reads a named dataset.** Its **Source type** is **Dataset**, and the dataset is `CleanedCustomers`:

![The source settings of the LoadCustomers data flow. Output stream name CleanedCustomers, with a description: import data from CleanedCustomers, transform column types and load into SQL table. Source type Dataset is selected rather than Inline, the dataset is CleanedCustomers, and Allow schema drift is ticked](screenshots/07-load-data-flow-source.png)

`CleanedCustomers` points at the file the cleaning step wrote. Its properties name the linked service and the full path:

![The Set properties panel for the CleanedCustomers dataset. Linked service LakeStorage, file path cleaned / customer/2023 / cleaned_0707_2023.csv, First row as header ticked, and Import schema From connection/store](screenshots/08-cleaned-customers-dataset.png)

This is the reason for the single named file in the cleaning step. The dataset points at one exact path, so the file at that path has to have a known name.

The other source type, **Inline**, keeps the location and format inside this one source, with no dataset. Microsoft's page on the [sink transformation](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-sink) gives the trade-off: "Dataset objects are reusable entities that can be used in other data flows and activities such as Copy", while inline datasets suit "one-off" uses. A named dataset is the right choice for a file that more than one step will read.

**The projection sets the column types.** On the source's **Projection** tab, each column gets a type:

![The Projection tab of the CleanedCustomers source in LoadCustomers. User ID and Age are integer. Subscription Type, Join Date, Last Payment Date, Country, Gender, Device and Plan Duration are string](screenshots/09-load-projection.png)

`User ID` and `Age` become integers. `Join Date` and `Last Payment Date` stay as strings, because each of them holds dates in two different formats.

**The sink creates the table.** The sink, called `Warehouse`, needs a dataset of type **Azure SQL Database**. Select **+ New** next to the dataset box, choose `DataWarehouse` as the linked service, and pick **New table** instead of an existing one, with schema `dbo` and table name `Subscribers`:

![The Set properties panel for a new sink dataset, AzureSqlTable1. Linked service DataWarehouse, New table selected, schema dbo and table name Subscribers](screenshots/10-warehouse-sink-dataset.png)

ADF creates `dbo.Subscribers` the first time the data flow writes to it, with a column for each column coming in, and a type to match its projection.

[Back to contents](#contents)

### 4.6 Chaining and running the pipeline

Back in `CustomerETL`, drag two **Data flow** activities onto the canvas, after the copy activity. Name them `CleanCustomers` and `LoadCustomers`, and on each one's **Settings** tab, pick the data flow of the same name.

Then connect them. Every activity has small handles on its right edge, one for each outcome. Drag from the green tick, **On success**, on `ExtractCustomer2023` to `CleanCustomers`, and from the one on `CleanCustomers` to `LoadCustomers`.

The arrow is a **dependency** *[a rule that one activity only starts after another has finished in a certain way]*. Microsoft's page on [pipelines and activities](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities) lists the conditions an arrow can have: Succeeded, Failed, Skipped and Completed. With **Succeeded**, "Activity B only runs if Activity A has a final status of succeeded". So the three activities form a chain: if the copy fails, nothing gets cleaned, and if the cleaning fails, nothing is loaded into the warehouse.

**Debug** runs the pipeline straight away, without a trigger:

![The CustomerETL pipeline: a Copy data activity ExtractCustomer2023, then a Data flow CleanCustomers, then a Data flow LoadCustomers, joined by green on-success arrows, each with a green tick. The Output tab shows pipeline status Succeeded and three activity runs, all Succeeded on AutoResolveIntegrationRuntime in West Europe: ExtractCustomer2023, Copy data, 21s. CleanCustomers, Data flow, 3m 10s. LoadCustomers, Data flow, 20s](screenshots/11-pipeline-run.png)

All three activities succeeded, one after the other. The **Integration runtime** column shows `AutoResolveIntegrationRuntime` for each of them, the default one ADF provides. The copy took 21 seconds and the cleaning took over three minutes, because data flows need Spark machines to run on, and ADF has to start them first.

Save your work with **Publish all**. Until you publish, the pipeline only exists in your editing session. A trigger, such as every Sunday at 2am, or whenever a new file lands in `customer-data`, would come next, through **Add trigger**.

[Back to contents](#contents)

## 5. What the pipeline didn't clean

The pipeline ran, and `dbo.Subscribers` has rows in it. Here are the first eight:

![Data preview of the Subscribers table. User ID and Age are numbers, every other column is text. The Join Date column holds 15-01-22, 5/9/2021, 28-02-23, 10/7/2022, 1/5/2023, 18-03-22, 9/12/2021 and 2/4/2023. The Last Payment Date column holds 10/6/2023, 22-06-23, 27-06-23, 26-06-23, 28-06-23, 27-06-23, 25-06-23 and 24-06-23](screenshots/12-subscribers-preview.png)

The subscription types are all filled in. But look at `Join Date` and `Last Payment Date`: they're still in two formats, side by side, and the **ABC** beside the column names says they're text, not dates.

So the warehouse can't do anything with those dates. It can't sort subscribers by when they joined, filter to customers who joined in 2022, or work out how long anyone has been subscribed, because to SQL Server `15-01-22` and `10/7/2022` are just two strings.

They're strings because a date type needs one format, and these columns have two. Choosing `dd-MM-yy` in the projection would misread every date written with slashes, and choosing `d/M/yyyy` would misread every date written with dashes. Loading them as text at least loses nothing.

Fixing them takes one more derived column in `CleanCustomers`, which tries each format in turn:

```text
coalesce(
  toDate(trim({Join Date}), 'dd-MM-yy'),
  toDate(trim({Join Date}), 'd/M/yyyy')
)
```

- `trim` removes spaces from either end of the value.
- `toDate` reads the string as a date in the format you give it. A value written in the other format doesn't match, and comes back null.
- `coalesce` returns the first argument that isn't null, so whichever format matched wins.

`Last Payment Date` needs the same expression, and `LastModifiedDate`, if it's kept, needs a third format, `dd/MM/yyyy`.

Even this fix makes an assumption. `9/12/2021` could be the 9th of December or the 12th of September, and the format string decides which. `d/M/yyyy` reads it as the 9th of December, which matches the other dates in the file, where the day comes first, but nothing in the data proves it. That's a question for whoever owns the source system, not something a pipeline can settle.

The file has more problems than the two handled here, and each one is another transformation in `CleanCustomers`. A real cleaned zone gets there one rule at a time, and the raw zone keeps the original, so each new rule can be run again over all of it.

> The pipeline moving the data is not the same as the data being clean.

[Back to contents](#contents)

## 6. What you learned

You've now followed a file from a source system, through a data lake, into the warehouse, with Azure Data Factory moving it at each step.

**A lake keeps everything, and a warehouse keeps what's ready.** The lake takes files as they come and decides what they mean when they're read. The warehouse decides first, and only takes what fits. That's why the lake sits in front of it in ELT.

**Data Lake Storage Gen2 is Blob Storage with real folders.** One setting, the hierarchical namespace, turns names with slashes into folders you can rename in one step and set permissions on. The big data tools expect exactly that.

**Zones stop a lake from becoming a swamp.** Raw, cleaned and curated tell you how far each file has come, and the raw zone stays untouched. When a cleaning rule is wrong, you fix it and run it again over data you still have.

**ADF is mostly a conductor.** Linked services say where the data is, datasets say which data, activities do the work, and the pipeline says in what order. Once you can sort the forms into those four, the Studio gets a lot less confusing.

**A green tick doesn't mean clean data.** Every activity in `CustomerETL` succeeded, and the dates in `dbo.Subscribers` are still text in two formats. The pipeline only does the cleaning you build into it.

[Back to contents](#contents)

## 7. Sources

1. Microsoft Learn, [Introduction to Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction)
2. Microsoft Learn, [Datasets in Azure Data Factory and Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services)
3. Microsoft Learn, [Pipelines and activities in Azure Data Factory and Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities)
4. Microsoft Learn, [Pipeline execution and triggers](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers)
5. Microsoft Learn, [Schema drift in mapping data flow](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-schema-drift)
6. Microsoft Learn, [Sink transformation in mapping data flow](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-sink)
7. Microsoft Learn, [Data transformation expression usage in mapping data flow](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-expressions-usage)
8. Microsoft Learn, [Introduction to Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)
9. Microsoft Learn, [Azure Data Lake Storage overview](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction)
10. Microsoft Learn, [Azure Data Lake Storage hierarchical namespace](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-namespace)
11. Microsoft Learn, [What is the medallion lakehouse architecture?](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion), Azure Databricks documentation

[Back to contents](#contents)
