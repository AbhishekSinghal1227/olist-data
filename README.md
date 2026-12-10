# Olist Azure Data Engineering Project (olist-data)

## Part 1: Ingestion (GitHub → Azure Data Factory → Azure Data Lake Gen2, Bronze layer)

This project moves raw e-commerce data from GitHub into the cloud using Microsoft Azure.
It is written for beginners, so every step explains **what** I did and **why**.

---

## 1. What is the goal of Part 1?

Take 9 CSV files that live on GitHub and copy them, untouched, into a storage area in Azure called the **Bronze layer** (the "raw data" zone).

```
GitHub (9 CSV files)  ──►  Azure Data Factory (copies the files)  ──►  Azure Data Lake Gen2 (bronze container)
```

Later parts will clean this data (Silver layer), build business-ready tables (Gold layer), and serve it to analysts through Azure Synapse.

---

## 2. About the dataset

**Olist** is a real Brazilian online marketplace. The public dataset covers about 100,000 orders placed between 2016 and 2018, with customers, products, sellers, payments and reviews. I downloaded it from Kaggle ("Brazilian E-Commerce Public Dataset by Olist"). It is licensed CC BY-NC-SA 4.0, so it is used here for learning with credit to Olist.

### The 9 files

| File | What it contains |
|---|---|
| `olist_orders_dataset.csv` | One row per order: status and purchase, approval, shipping and delivery dates |
| `olist_order_items_dataset.csv` | One row per item inside an order: product, seller, price, freight |
| `olist_order_payments_dataset.csv` | Payment type, installments and value for each order |
| `olist_order_reviews_dataset.csv` | Customer review score and comments for each order |
| `olist_customers_dataset.csv` | Customer location (city, state, zip prefix) |
| `olist_products_dataset.csv` | Product category and physical size and weight |
| `olist_sellers_dataset.csv` | Seller location (city, state, zip prefix) |
| `olist_geolocation_dataset.csv` | Latitude and longitude for each zip prefix (the biggest file, about 60 MB) |
| `product_category_name_translation.csv` | Category names translated from Portuguese to English |

### How the files are linked

Tables connect through shared ID columns (keys). `orders` is the centre.

```
                    order_payments
                          │ order_id
reviews ── order_id ── ORDERS ── order_id ── order_items ── product_id ── products
                          │                        │                          │
                    customer_id                seller_id              category name
                          │                        │                          │
                      customers                 sellers               category_translation
                          │                        │
                          └──── zip_code_prefix ───┴──── geolocation
```

- `orders` links to `order_items`, `order_payments` and `order_reviews` through `order_id`, and to `customers` through `customer_id`.
- `order_items` links to `products` (`product_id`) and `sellers` (`seller_id`).
- `customers`, `sellers` and `geolocation` share `zip_code_prefix`.
- `products` links to `product_category_name_translation` through the category name.

### Things to watch for in later parts

- `customer_id` is created per order. Use `customer_unique_id` to count real repeat customers.
- Joining orders to both items and payments multiplies rows. Summarise each to order level first.
- Zip codes such as `01037` start with a zero. Read them as text, or the zero is lost.
- `geolocation` has many rows per zip prefix and needs de-duplicating.

---

## 3. Key terms in plain English

| Term | Simple meaning |
|---|---|
| **Resource group** | A folder in Azure that holds everything for one project. Delete it and everything inside is deleted. |
| **Storage account** | An Azure service that stores files. |
| **ADLS Gen2** | A storage account with *hierarchical namespace* switched on, which gives real folders. This is Azure's data lake. |
| **Container** | A top-level folder inside the storage account. |
| **Bronze / Silver / Gold** | Three zones of a data lake: raw data, cleaned data, business-ready data. |
| **Azure Data Factory (ADF)** | A tool that moves data and runs workflows. It does not store data. |
| **Integration Runtime** | The compute ADF uses to do the work. The built-in `AutoResolveIntegrationRuntime` was enough here. |
| **Linked service** | A saved connection to a system (like a saved contact: address plus login). |
| **Dataset** | A description of data: its format (CSV) and where it is. |
| **Pipeline** | A workflow made of steps. |
| **Activity** | One step in a pipeline. Here, a Copy activity. |
| **Source / Sink** | Source = where data is read from. Sink = where data is written to. |
| **Debug** | Runs the pipeline now. This is the step that actually moves the data. |
| **Publish** | Saves your work in Data Factory. It moves no data. |

---

## 4. Step-by-step

### Step 1: Get the data and put it on GitHub

Azure Data Factory cannot read files from my laptop, so the files must be on the internet first.

1. Downloaded the dataset from Kaggle and unzipped it (9 CSV files).
2. Created a **public** GitHub repository named `olist-data`.
3. Uploaded 8 files with the GitHub web uploader. The web uploader rejects files over 25 MB, so the 60 MB `olist_geolocation_dataset.csv` was added with **GitHub Desktop** (clone, copy the file in, commit, push).
4. Opened a file, clicked **Raw**, and confirmed plain CSV text appeared. This proves Data Factory can read it.

The raw address of a file looks like this:
```
https://raw.githubusercontent.com/AbhishekSinghal1227/olist-data/main/olist_orders_dataset.csv
```

### Step 2: Create a resource group

In the Azure portal: **Resource groups → Create**.
- Name: `rg-olist-de-project`
- Region: India South Central (used for every resource in this project)

*Why:* it keeps the whole project in one place, makes cost tracking easy, and lets me delete everything with one click when finished.

### Step 3: Create the storage account (ADLS Gen2)

**Storage accounts → Create**
- Resource group: `rg-olist-de-project`
- Name: `oliststorage01` (lowercase letters and numbers only, unique across Azure)
- Performance: Standard. Redundancy: LRS (cheapest, fine for learning)
- **Advanced tab → Enable hierarchical namespace.** This one setting turns a normal storage account into a data lake. It cannot be changed later.

I confirmed it afterwards under **Overview → Properties → Hierarchical namespace: Enabled**.

### Step 4: Create the containers

Storage account → **Data storage → Containers → + Container** (all Private):

| Container | Purpose |
|---|---|
| `bronze` | Raw data, exactly as received |
| `silver` | Cleaned data (Part 2) |
| `gold` | Business-ready data (Part 3) |

This three-zone layout is called the **medallion architecture**. (`$logs` is a system container that Azure creates by itself. I left it alone.)

### Step 5: Create the Data Factory

**Data factories → Create**
- Resource group: `rg-olist-de-project`
- Name: `olist-datafactory01`
- Region: India South Central
- Version: **V2**
- Git configuration: **Configure Git later**

Then **Launch studio**, which opens ADF Studio, the screen where pipelines are built.

### Step 6: Create the linked services (the connections)

In ADF Studio: **Manage → Linked services → + New**.

**Linked service 1: the source (GitHub)**
- Type: **HTTP**
- Name: `linkedservice_http_github`
- Integration runtime: `AutoResolveIntegrationRuntime`
- Base URL: `https://raw.githubusercontent.com/AbhishekSinghal1227/olist-data/main/` (it must end with `/`)
- Server certificate validation: Enable
- Authentication type: **Anonymous** (the repo is public)
- **Test connection** succeeded, then **Create**

*Why HTTP?* GitHub's raw links are ordinary web addresses, and HTTP is the connector for reading files from a web address.

**Linked service 2: the destination (data lake)**
- Type: **Azure Data Lake Storage Gen2**
- Name: `linkedservice_adls_oliststorage01`
- Authentication type: **Account key**
- Storage account: `oliststorage01`
- **Test connection** succeeded, then **Create**

*Note:* this connects to the whole storage account. The container is chosen later, in the dataset.

Then **Publish all** to save both.

### Step 7: Create the source dataset

**Author → Datasets → New dataset → HTTP → DelimitedText** (DelimitedText means CSV).

- Name: `dataset_http_csv_github`
- Linked service: `linkedservice_http_github`
- First row as header: ticked (row 1 holds the column names)
- Import schema: None

Two extra settings so that **one dataset can describe all 9 files**:
1. **Parameters** tab → **+ New** → name `file_name`, type String. A parameter is a blank slot filled in at run time.
2. **Connection** tab → Relative URL → **Add dynamic content** → `@dataset().file_name`

How the address is built:
```
Base URL (linked service)  +  file_name (parameter)  =  full address
https://raw.githubusercontent.com/.../main/  +  olist_orders_dataset.csv
```

### Step 8: Create the sink dataset

**New dataset → Azure Data Lake Storage Gen2 → DelimitedText**.

- Name: `dataset_adls_csv_bronze`
- Linked service: `linkedservice_adls_oliststorage01`
- File path: File system = `bronze`, Directory and File name left empty
- First row as header: ticked
- Import schema: None
- **Parameters** tab: add `file_name` (String)
- **Connection** tab: File name = `@dataset().file_name`

*Note:* the sink has no Relative URL. Its File name box (the third box in the File path row) takes the expression.

### Step 9: Build the pipeline

**Author → Pipelines → New pipeline**, named `pipeline_ingest_olist_to_bronze`.

1. Dragged the **Copy data** activity from **Move and transform** onto the canvas, once per file (9 in total).
2. Renamed each one in its **General** tab so the pipeline is readable (for example `Copy_olist_orders_dataset`).
3. In every Copy activity:
   - **Source** tab: dataset `dataset_http_csv_github`
   - **Sink** tab: dataset `dataset_adls_csv_bronze`
   - `file_name` set to that file's name in **both** Source and Sink. Only the file name is typed, never the full URL.
4. Clicked **Validate** (it checks for errors and moves nothing).
5. Clicked **Debug** (it runs the copies and moves the data). All 9 activities showed **Succeeded**.
6. Clicked **Publish all** to save everything to the factory.

### Step 10: Verify the result

Azure portal → `oliststorage01` → **Containers → bronze**.

All 9 files were there, none empty, with the largest being `olist_geolocation_dataset.csv` at about 60 MB.

**Part 1 is complete.**

---

## 5. The whole flow in one picture

```
Kaggle ──download──► laptop ──push──► GitHub repo olist-data (public)
                                         │
                       linked service: linkedservice_http_github
                                         │
                                         ▼
                 Azure Data Factory: pipeline_ingest_olist_to_bronze
                 (9 Copy activities, each using the 2 datasets)
                                         │
                       linked service: linkedservice_adls_oliststorage01
                                         │
                                         ▼
                 Azure Data Lake Gen2 → bronze container (9 raw CSV files)
```

---

## 6. Problems I hit and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| Geolocation file would not upload to GitHub | The web uploader limit is 25 MB | Used GitHub Desktop (clone, copy file, commit, push) |
| Pipeline said "No value provided for parameter file_name" | The `file_name` value was not filled in the Copy activity | Entered the value (the `</>` code view works when the box is hidden) |
| `file_name` showed in the Source tab but not in the Sink tab | The sink dataset's parameter was missing or empty, and its File name box did not hold `@dataset().file_name` | Added `file_name` in the sink dataset's Parameters tab, set File name to `@dataset().file_name`, then reselected the dataset in the Sink tab |
| Files could end up with the wrong name | Without a sink file name, ADF picks a name itself | Fixed the sink dataset, deleted the stray files, and re-ran Debug |

## 7. Lessons learned

- **Debug moves data. Validate and Publish do not.**
- Source and sink `file_name` must hold the same file name, or a file is saved under the wrong name.
- The Base URL must start with `https://`, use `raw.githubusercontent.com` (not `github.com`), and end with `/`.
- A parameter row only counts if its Name box has text. An empty row does nothing.
- One parameterized dataset replaces nine separate ones.
- A linked service is the connection. A dataset describes the data. A pipeline does the work.

## 8. What's next

- **Part 2:** clean the data with Azure Databricks (PySpark, Delta) and save it to the `silver` container.
- **Part 3:** build a star schema and business tables in the `gold` container.
- **Part 4:** serve the data with Azure Synapse Analytics and answer business questions.
- **Upgrade:** replace the 9 Copy activities with one **Lookup + ForEach** loop driven by a file list.

## 9. Credits

Dataset: "Brazilian E-Commerce Public Dataset by Olist", published by Olist on Kaggle (CC BY-NC-SA 4.0).
