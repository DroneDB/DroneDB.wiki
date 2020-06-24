# Description

The goal of this document is to describe desired behaviors / functions of the "ddb" command line utility. This document should guide development efforts.

## 1. Information Display

**Purposes:**
 - Examine aerial data file(s) and folder(s)
 - Display in various formats such as TEXT,CSV,JSON,GEOJSON (when spatial fields are available).

**Syntax:**

`ddb info [FILES|DIRECTORIES] [FLAGS]`

## 2. One-command Sharing

**Purposes:**
 - Immediately share files and folders with a compatible repository software (to be created).
 - Uploads files in parallel to avoid traffic limit filters, with automatic retries and sha256 checks for integrity.
 - Asks for login credentials if not logged in (see also 5.1).

**Syntax:**

`ddb share [FILES|DIRECTORIES] [FLAGS] [orgname/dataset] [--password <pwd>]` (defaults to dronedb.app/orgname/dataset, allow password for private viewing)

`ddb share [FILES|DIRECTORIES] [FLAGS] [mycustomserver:PORT/orgname/dataset] [--password <pwd>]` (custom server)

Returns: `A Web URL to view the resulting dataset`

## 3. Database Operations

### 3.1 Create Database

**Syntax:**

`ddb init`

`ddb init --tag myorg/dataset` (store reference to remote)

### 3.2 Add Files to Database

**Syntax:**

`ddb add [FILES|FOLDERS]`

### 3.3 Remove Files from Database

**Syntax:**

`ddb rm [FILES|FOLDERS]`

Note that files should never be removed from file system. Only from the database reference.

### 3.3 Sync Files between Database / File System

**Syntax:**

`ddb sync`

### 3.4 Push Database to Remote (similar to share, but with database)

**Syntax:**

`ddb push [orgname/dataset] [FLAGS]`

`ddb push [http(s)://mycustomserver/orgname/dataset] [FLAGS]`

`ddb push` (should know if a remote is associated with it)

### 4.5 Pull Database from Remote

**Syntax:**

`ddb pull [orgname/dataset] [FLAGS]`

`ddb pull [mycustomserver:PORT/orgname/dataset] [FLAGS]`

### 4.6 Set Database Info

**Syntax:**

`ddb set author.name "John Doe"`

`ddb set author.email "john.doe@gmail.com"`

`ddb set license "CC BY SA"`

(Probably some more)

### 4.7 Set Database Tag

**Purpose:**

Change/set tag of database (which also indicates the remote).

**Syntax:**

`ddb tag myorg/dataset`

`ddb tag mycustomserver[:PORT]/myorg/dataset`


### 5. Authentication with remote

### 5.1 Login

**Syntax:**

`ddb login` (defaults to https://dronedb.app)

`ddb login mycustomserver:PORT`

### 5.2 Logout

`ddb logout` (logout from all)

### 6. Project image footprints

**Purpose:**

Utility function to generate GeoTIFFs from normal JPG aerial images which have:
 * GPS information
 * Focal Length / CCD Width
 * Gimbal Information

**Syntax:**

`ddb geoproj projected.tif IMG_0001.JPG [FLAGS]`

`ddb geoproj directory/ *.JPG [FLAGS]`

### 7. Generate thumbnails

**Syntax:**

`ddb thumbs thumb.png IMG_0001.JPG [--size 20%] [FLAGS]` (20% of original)

`ddb thumbs directory/ *.JPG [--size 200] [FLAGS]` (largest side = 200px)

