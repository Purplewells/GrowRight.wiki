# Data Entity: User

## Description
Each represents a system user, identified primarily by their phone number. Users can interact via USSD or the web app.

## Attributes

| Column Name  | Data Type       | Constraints                      | Description                     |
|--------------|-----------------|---------------------------------|---------------------------------|
| UserId       | INT             | PRIMARY KEY, IDENTITY(1,1)      | Unique user identifier           |
| PhoneNumber  | NVARCHAR(20)    | NOT NULL, UNIQUE                | User's phone number              |
| CreatedAt    | DATETIME2       | NOT NULL DEFAULT SYSUTCDATETIME() | Timestamp of user registration |

## T-SQL Create Table Script

```sql
CREATE TABLE [User] (
    UserId INT IDENTITY(1,1) PRIMARY KEY,
    Username NVARCHAR(100) UNIQUE NOT NULL,
    Email NVARCHAR(255) UNIQUE NOT NULL,
    PhoneNumber NVARCHAR(20),
    PasswordHash NVARCHAR(255) NOT NULL,
    IsActive BIT DEFAULT 1,
    CreatedAt DATETIME DEFAULT GETDATE()
);

CREATE TABLE [Role] (
    RoleId INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(50) UNIQUE NOT NULL,
    Description NVARCHAR(255)
);

CREATE TABLE UserRole (
    UserId INT NOT NULL,
    RoleId INT NOT NULL,
    AssignedAt DATETIME DEFAULT GETDATE(),
    PRIMARY KEY (UserId, RoleId),
    FOREIGN KEY (UserId) REFERENCES [User](UserId),
    FOREIGN KEY (RoleId) REFERENCES [Role](RoleId)
);

Defines what each role can do.
CREATE TABLE [Permission] (
    PermissionId INT IDENTITY(1,1) PRIMARY KEY,
    Code NVARCHAR(50) UNIQUE NOT NULL,            -- e.g. 'can_create_listing'
    Name NVARCHAR(100) NOT NULL,                  -- Human-friendly name
    Description NVARCHAR(255),
    GroupName NVARCHAR(100),                      -- e.g. 'Marketplace', 'Inventory'
    Scope NVARCHAR(50) DEFAULT 'Global',          -- 'Global', 'Farm', 'User', etc.
    IsActive BIT DEFAULT 1
);


Maps permissions to roles.
CREATE TABLE RolePermission (
    RoleId INT NOT NULL,
    PermissionId INT NOT NULL,
    PRIMARY KEY (RoleId, PermissionId),
    FOREIGN KEY (RoleId) REFERENCES [Role](RoleId),
    FOREIGN KEY (PermissionId) REFERENCES [Permission](PermissionId)
);

-- UserSession / LoginAudit (optional)
-- Tracks login history or session data
CREATE TABLE UserSession (
    SessionId UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    UserId INT NOT NULL,
    IPAddress NVARCHAR(45),
    DeviceInfo NVARCHAR(255),
    LoginTime DATETIME DEFAULT GETDATE(),
    LogoutTime DATETIME,
    FOREIGN KEY (UserId) REFERENCES [User](UserId)
);

--It makes your authentication system:
CREATE TABLE UserRole (
    UserId INT NOT NULL,
    RoleId INT NOT NULL,
    AssignedAt DATETIME DEFAULT GETDATE(),
    PRIMARY KEY (UserId, RoleId),
    CONSTRAINT FK_UserRole_User FOREIGN KEY (UserId) REFERENCES [User](UserId),
    CONSTRAINT FK_UserRole_Role FOREIGN KEY (RoleId) REFERENCES [Role](RoleId)
);


```

# 2. Session
# Data Entity: Session

## Description
Tracks USSD or web sessions with session state and user association.

## Attributes

| Column Name   | Data Type       | Constraints                   | Description                         |
|---------------|-----------------|-------------------------------|-------------------------------------|
| SessionId     | UNIQUEIDENTIFIER| PRIMARY KEY                   | Unique session identifier           |
| UserId        | INT             | NOT NULL, FOREIGN KEY         | References the User                  |
| PhoneNumber   | NVARCHAR(20)    | NOT NULL                     | Phone number associated with session|
| StartTime     | DATETIME2       | NOT NULL DEFAULT SYSUTCDATETIME() | When session started           |
| LastActivity  | DATETIME2       | NOT NULL                     | Last interaction timestamp          |

## T-SQL Create Table Script

```sql
CREATE TABLE dbo.Session
(
    SessionId UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    UserId INT NOT NULL,
    PhoneNumber NVARCHAR(20) NOT NULL,
    StartTime DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
    LastActivity DATETIME2 NOT NULL,
    CONSTRAINT FK_Session_User FOREIGN KEY (UserId) REFERENCES dbo.[User](UserId)
);
```

# 3. Crop
# Data Entity: Crop

## Description
Stores supported crops available for recommendations.
## Attributes

| Column Name  | Data Type       | Constraints                   | Description             |
|--------------|-----------------|-------------------------------|-------------------------|
| CropId       | INT             | PRIMARY KEY, IDENTITY(1,1)    | Unique crop identifier   |
| Name         | NVARCHAR(100)   | NOT NULL                     | Crop name                |
| Description  | NVARCHAR(MAX)   | NULL                         | Optional crop description|

## T-SQL Create Table Script

```sql
CREATE TABLE dbo.Crop
(
    CropId INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Description NVARCHAR(MAX) NULL
);
```

# 4. Supplier
# Data Entity: Supplier

## Description
Local suppliers matched based on location to provide contact info and details.

## Attributes

| Column Name    | Data Type       | Constraints                   | Description                    |
|----------------|-----------------|-------------------------------|--------------------------------|
| SupplierId     | INT             | PRIMARY KEY, IDENTITY(1,1)    | Unique supplier identifier     |
| Name           | NVARCHAR(200)   | NOT NULL                     | Supplier name                  |
| ContactNumber  | NVARCHAR(20)    | NOT NULL                     | Supplier phone number          |
| LocationGPS    | NVARCHAR(50)    | NULL                         | GPS coordinates (lat,long)     |
| LGA            | NVARCHAR(50)    | NULL                         | Local Government Area code     |

## T-SQL Create Table Script

```sql
CREATE TABLE dbo.Supplier
(
    SupplierId INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(200) NOT NULL,
    ContactNumber NVARCHAR(20) NOT NULL,
    LocationGPS NVARCHAR(50) NULL,
    LGA NVARCHAR(50) NULL
);
```

# 5. Recommendation
# Data Entity: Recommendation

## Description
The backend system generates and stores crop recommendations, which are location-specific and linked to crops and suppliers.

## Attributes

| Column Name        | Data Type       | Constraints                   | Description                      |
|--------------------|-----------------|-------------------------------|----------------------------------|
| RecommendationId   | INT             | PRIMARY KEY, IDENTITY(1,1)    | Unique recommendation ID         |
| CropId             | INT             | NOT NULL, FOREIGN KEY          | Crop being recommended           |
| LocationType       | VARCHAR(10)     | NOT NULL CHECK ('LGA','GPS')  | Location type (LGA or GPS)       |
| LocationValue      | NVARCHAR(100)   | NOT NULL                      | Location identifier (LGA code or GPS string) |
| RecommendationText | NVARCHAR(MAX)   | NOT NULL                      | Text of the recommendation       |
| SupplierId         | INT             | NULL, FOREIGN KEY             | Linked supplier (optional)       |
| CreatedAt          | DATETIME2       | NOT NULL DEFAULT SYSUTCDATETIME() | Timestamp of creation          |

## T-SQL Create Table Script

```sql
CREATE TABLE dbo.Recommendation
(
    RecommendationId INT IDENTITY(1,1) PRIMARY KEY,
    CropId INT NOT NULL,
    LocationType VARCHAR(10) NOT NULL CHECK (LocationType IN ('LGA', 'GPS')),
    LocationValue NVARCHAR(100) NOT NULL,
    RecommendationText NVARCHAR(MAX) NOT NULL,
    SupplierId INT NULL,
    CreatedAt DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT FK_Recommendation_Crop FOREIGN KEY (CropId) REFERENCES dbo.Crop(CropId),
    CONSTRAINT FK_Recommendation_Supplier FOREIGN KEY (SupplierId) REFERENCES dbo.Supplier(SupplierId)
);
```

# 6. Feedback
# Data Entity: Feedback

## Description
Stores user feedback and ratings related to recommendations.

## Attributes

| Column Name         | Data Type       | Constraints                   | Description                  |
|---------------------|-----------------|-------------------------------|------------------------------|
| FeedbackId          | INT             | PRIMARY KEY, IDENTITY(1,1)    | Unique feedback identifier   |
| UserId              | INT             | NOT NULL, FOREIGN KEY          | User providing feedback      |
| RecommendationId    | INT             | NOT NULL, FOREIGN KEY          | Related recommendation       |
| Rating              | INT             | NULL CHECK (Rating BETWEEN 1 AND 5) | Numeric rating (1-5)      |
| Comments            | NVARCHAR(MAX)   | NULL                         | Optional textual feedback    |
| CreatedAt           | DATETIME2       | NOT NULL DEFAULT SYSUTCDATETIME() | Timestamp of feedback      |

## T-SQL Create Table Script

```sql
CREATE TABLE dbo.Feedback
(
    FeedbackId INT IDENTITY(1,1) PRIMARY KEY,
    UserId INT NOT NULL,
    RecommendationId INT NOT NULL,
    Rating INT NULL CHECK (Rating BETWEEN 1 AND 5),
    Comments NVARCHAR(MAX) NULL,
    CreatedAt DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT FK_Feedback_User FOREIGN KEY (UserId) REFERENCES dbo.[User](UserId),
    CONSTRAINT FK_Feedback_Recommendation FOREIGN KEY (RecommendationId) REFERENCES dbo.Recommendation(RecommendationId)
);
```
```
CREATE TABLE dbo.Location
(
    LocationId INT IDENTITY(1,1) PRIMARY KEY,
    LocationType VARCHAR(10) NOT NULL CHECK (LocationType IN ('LGA', 'GPS')),
    LocationCode NVARCHAR(50) NOT NULL,
    Latitude DECIMAL(9,6) NULL,
    Longitude DECIMAL(9,6) NULL,
    Region NVARCHAR(100) NULL,
    State NVARCHAR(100) NULL,
    Country NVARCHAR(100) NULL,

    CONSTRAINT UQ_Location_Code_Type UNIQUE (LocationType, LocationCode)
);
```

```
CREATE TABLE dbo.Notification
(
    NotificationId INT IDENTITY(1,1) PRIMARY KEY,
    UserId INT NULL,
    PhoneNumber NVARCHAR(20) NOT NULL,
    MessageText NVARCHAR(MAX) NOT NULL,
    SentAt DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
    Status VARCHAR(50) NULL,          -- e.g., Sent, Failed, Delivered
    GatewayResponse NVARCHAR(500) NULL,

    CONSTRAINT FK_Notification_User FOREIGN KEY (UserId) REFERENCES dbo.[User](UserId)
);
```
```
CREATE TABLE dbo.UserPreferences
(
    UserPreferenceId INT IDENTITY(1,1) PRIMARY KEY,
    UserId INT NOT NULL,
    PreferredLanguage NVARCHAR(10) NULL,      -- e.g., 'en', 'fr'
    NotificationFrequency VARCHAR(20) NULL,   -- e.g., 'daily', 'weekly'
    PreferredCrops NVARCHAR(MAX) NULL,        -- JSON or CSV list of CropIds
    SubscriptionStatus VARCHAR(20) NULL,      -- e.g., 'active', 'inactive'

    CONSTRAINT FK_UserPreferences_User FOREIGN KEY (UserId) REFERENCES dbo.[User](UserId)
);
```
```
CREATE TABLE dbo.CropGrowthStage
(
    CropGrowthStageId INT IDENTITY(1,1) PRIMARY KEY,
    CropId INT NOT NULL,
    StageName NVARCHAR(100) NOT NULL,          -- e.g., 'Planting', 'Flowering'
    Description NVARCHAR(MAX) NULL,

    CONSTRAINT FK_CropGrowthStage_Crop FOREIGN KEY (CropId) REFERENCES dbo.Crop(CropId)
);

```

```
CREATE TABLE dbo.AdminStaff
(
    AdminStaffId INT IDENTITY(1,1) PRIMARY KEY,
    Username NVARCHAR(100) NOT NULL UNIQUE,
    PasswordHash NVARCHAR(500) NOT NULL,
    Email NVARCHAR(200) NULL,
    Role NVARCHAR(50) NOT NULL,                 -- e.g., 'Admin', 'Agronomist'
    CreatedAt DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
);
```

```
CREATE TABLE dbo.AuditLog
(
    AuditLogId INT IDENTITY(1,1) PRIMARY KEY,
    TableName NVARCHAR(100) NOT NULL,
    RecordId INT NOT NULL,
    Action NVARCHAR(20) NOT NULL,               -- e.g., 'INSERT', 'UPDATE', 'DELETE'
    OldValue NVARCHAR(MAX) NULL,
    NewValue NVARCHAR(MAX) NULL,
    PerformedBy NVARCHAR(100) NULL,
    PerformedAt DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
);

```

```
CREATE TABLE dbo.PaymentSubscription
(
    PaymentSubscriptionId INT IDENTITY(1,1) PRIMARY KEY,
    UserId INT NOT NULL,
    SubscriptionType NVARCHAR(100) NOT NULL,   -- e.g., 'Free', 'Premium'
    StartDate DATETIME2 NOT NULL,
    EndDate DATETIME2 NULL,
    IsActive BIT NOT NULL DEFAULT 1,

    CONSTRAINT FK_PaymentSubscription_User FOREIGN KEY (UserId) REFERENCES dbo.[User](UserId)
);
```

```
CREATE TABLE dbo.Analytics
(
    AnalyticsId INT IDENTITY(1,1) PRIMARY KEY,
    EventType NVARCHAR(100) NOT NULL,           -- e.g., 'RecommendationViewed', 'FeedbackSubmitted'
    UserId INT NULL,
    RecommendationId INT NULL,
    EventTime DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
    Metadata NVARCHAR(MAX) NULL,                 -- JSON metadata for additional context

    CONSTRAINT FK_Analytics_User FOREIGN KEY (UserId) REFERENCES dbo.[User](UserId),
    CONSTRAINT FK_Analytics_Recommendation FOREIGN KEY (RecommendationId) REFERENCES dbo.Recommendation(RecommendationId)
);

```

```
-- Farm Table
CREATE TABLE Farm (
    FarmId INT IDENTITY(1,1) PRIMARY KEY,
    UserId INT NOT NULL,  -- FK to User table
    Name NVARCHAR(100) NOT NULL,
    Location NVARCHAR(200),
    Size DECIMAL(10,2), -- e.g., in hectares or acres
    SoilType NVARCHAR(50),
    CreatedAt DATETIME DEFAULT GETDATE(),
    CONSTRAINT FK_Farm_User FOREIGN KEY (UserId) REFERENCES [User](UserId)
);

-- FarmAsset Table
CREATE TABLE FarmAsset (
    AssetId INT IDENTITY(1,1) PRIMARY KEY,
    FarmId INT NOT NULL,
    Type NVARCHAR(50) NOT NULL,
    Description NVARCHAR(255),
    PurchaseDate DATE,
    Status NVARCHAR(50), -- e.g., Active, Maintenance, Retired
    CreatedAt DATETIME DEFAULT GETDATE(),
    CONSTRAINT FK_FarmAsset_Farm FOREIGN KEY (FarmId) REFERENCES Farm(FarmId)
);

-- InventoryItem Table
CREATE TABLE InventoryItem (
    ItemId INT IDENTITY(1,1) PRIMARY KEY,
    SupplierId INT NOT NULL,
    Name NVARCHAR(100) NOT NULL,
    Category NVARCHAR(50),
    Quantity INT DEFAULT 0,
    Price DECIMAL(18,2) NOT NULL,
    CreatedAt DATETIME DEFAULT GETDATE(),
    CONSTRAINT FK_InventoryItem_Supplier FOREIGN KEY (SupplierId) REFERENCES Supplier(SupplierId)
);

-- Order Table
CREATE TABLE [Order] (
    OrderId INT IDENTITY(1,1) PRIMARY KEY,
    BuyerId INT NOT NULL,
    SupplierId INT NOT NULL,
    OrderDate DATETIME DEFAULT GETDATE(),
    Status NVARCHAR(50) DEFAULT 'Pending', -- e.g., Pending, Completed, Cancelled
    TotalAmount DECIMAL(18,2) NOT NULL,
    CONSTRAINT FK_Order_Buyer FOREIGN KEY (BuyerId) REFERENCES [User](UserId),
    CONSTRAINT FK_Order_Supplier FOREIGN KEY (SupplierId) REFERENCES Supplier(SupplierId)
);

-- PaymentTransaction Table
CREATE TABLE PaymentTransaction (
    TransactionId INT IDENTITY(1,1) PRIMARY KEY,
    UserId INT NOT NULL,
    Amount DECIMAL(18,2) NOT NULL,
    PaymentMethod NVARCHAR(50), -- e.g., Card, MobileMoney, BankTransfer
    Status NVARCHAR(50), -- e.g., Completed, Failed, Pending
    TransactionDate DATETIME DEFAULT GETDATE(),
    CONSTRAINT FK_PaymentTransaction_User FOREIGN KEY (UserId) REFERENCES [User](UserId)
);

-- MarketplaceListing Table
CREATE TABLE MarketplaceListing (
    ListingId INT IDENTITY(1,1) PRIMARY KEY,
    SellerId INT NOT NULL, -- FK to User or Supplier depending on model
    ProductId INT NOT NULL, -- FK to Crop or Product table (depending on your model)
    Price DECIMAL(18,2) NOT NULL,
    Quantity INT NOT NULL,
    Description NVARCHAR(255),
    CreatedAt DATETIME DEFAULT GETDATE(),
    CONSTRAINT FK_MarketplaceListing_Seller FOREIGN KEY (SellerId) REFERENCES [User](UserId),
    -- If Product table exists, add FK here:
    -- CONSTRAINT FK_MarketplaceListing_Product FOREIGN KEY (ProductId) REFERENCES Product(ProductId)
);

-- Task / WorkOrder Table
CREATE TABLE Task (
    TaskId INT IDENTITY(1,1) PRIMARY KEY,
    AssignedTo INT NOT NULL, -- FK to User or AdminStaff
    Status NVARCHAR(50) DEFAULT 'Open', -- e.g., Open, InProgress, Completed, Cancelled
    Priority NVARCHAR(20) DEFAULT 'Normal', -- e.g., Low, Normal, High, Critical
    Description NVARCHAR(500),
    DueDate DATE,
    CreatedAt DATETIME DEFAULT GETDATE(),
    CONSTRAINT FK_Task_AssignedTo FOREIGN KEY (AssignedTo) REFERENCES [User](UserId)
);
```

## Schema Diagram
## Data Model
``` mermaid
erDiagram
    USER {
        int UserId PK
        nvarchar PhoneNumber
        nvarchar UserName
        datetime CreatedAt
    }

    CROP {
        int CropId PK
        nvarchar CropName
        nvarchar Description
    }

    RECOMMENDATION {
        int RecommendationId PK
        int UserId FK
        int CropId FK
        nvarchar Location
        datetime RecommendedAt
        nvarchar Details
    }

    SUPPLIER {
        int SupplierId PK
        nvarchar Name
        nvarchar PhoneNumber
        decimal Latitude
        decimal Longitude
        nvarchar LGA
    }

    USERFEEDBACK {
        int FeedbackId PK
        int UserId FK
        int RecommendationId FK
        datetime FeedbackDate
        nvarchar FeedbackText
    }

    LOCATION {
        int LocationId PK
        varchar LocationType
        nvarchar LocationCode
        decimal Latitude
        decimal Longitude
        nvarchar Region
        nvarchar State
        nvarchar Country
    }

    NOTIFICATION {
        int NotificationId PK
        int UserId FK
        nvarchar PhoneNumber
        nvarchar MessageText
        datetime SentAt
        nvarchar Status
        nvarchar GatewayResponse
    }

    USERPREFERENCES {
        int UserPreferenceId PK
        int UserId FK
        nvarchar PreferredLanguage
        varchar NotificationFrequency
        nvarchar PreferredCrops
        varchar SubscriptionStatus
    }

    CROPGROWTHSTAGE {
        int CropGrowthStageId PK
        int CropId FK
        nvarchar StageName
        nvarchar Description
    }

    ADMINSTAFF {
        int AdminStaffId PK
        nvarchar Username
        nvarchar PasswordHash
        nvarchar Email
        nvarchar Role
        datetime CreatedAt
    }

    AUDITLOG {
        int AuditLogId PK
        nvarchar TableName
        int RecordId
        nvarchar Action
        nvarchar OldValue
        nvarchar NewValue
        nvarchar PerformedBy
        datetime PerformedAt
    }

    PAYMENTSUBSCRIPTION {
        int PaymentSubscriptionId PK
        int UserId FK
        nvarchar SubscriptionType
        datetime StartDate
        datetime EndDate
        bit IsActive
    }

    ANALYTICS {
        int AnalyticsId PK
        nvarchar EventType
        int UserId FK
        int RecommendationId FK
        datetime EventTime
        nvarchar Metadata
    }

    %% Relationships
    USER ||--o{ RECOMMENDATION : "makes"
    USER ||--o{ USERFEEDBACK : "gives"
    USER ||--o{ NOTIFICATION : "receives"
    USER ||--o{ USERPREFERENCES : "has"
    USER ||--o{ PAYMENTSUBSCRIPTION : "subscribes"
    USER ||--o{ ANALYTICS : "generates"
    
    CROP ||--o{ RECOMMENDATION : "about"
    CROP ||--o{ CROPGROWTHSTAGE : "has_stages"

    RECOMMENDATION ||--o{ USERFEEDBACK : "receives"
    RECOMMENDATION ||--o{ ANALYTICS : "tracked_by"

    SUPPLIER }o--|| LOCATION : "located_at"
    RECOMMENDATION }o--|| LOCATION : "associated_with"

