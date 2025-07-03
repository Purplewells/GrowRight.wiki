-- Microsoft SQL Server T-SQL script generated from Prisma schema

```
CREATE TABLE [Users] (
  [UserId] INT IDENTITY(1,1) PRIMARY KEY,
  [PhoneNumber] NVARCHAR(100) NOT NULL UNIQUE,
  [FirstName] NVARCHAR(100),
  [LastName] NVARCHAR(100),
  [Email] NVARCHAR(100) UNIQUE,
  [Role] NVARCHAR(50) DEFAULT 'USER',
  [IsActive] BIT DEFAULT 1,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME()
);
```
```
CREATE TABLE [UserPreferences] (
  [UserPreferencesId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT UNIQUE,
  [PreferredCrops] NVARCHAR(MAX),
  [LocationPreference] NVARCHAR(255),
  [NotificationSettings] NVARCHAR(MAX),
  [LanguagePreference] NVARCHAR(10) DEFAULT 'en',
  [MeasurementUnit] NVARCHAR(10) DEFAULT 'metric',
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE
);
```
```
CREATE TABLE [Locations] (
  [LocationId] INT IDENTITY(1,1) PRIMARY KEY,
  [Name] NVARCHAR(255) NOT NULL,
  [Type] NVARCHAR(50) NOT NULL,
  [ParentLocationId] INT,
  [Coordinates] NVARCHAR(255),
  [Boundary] NVARCHAR(MAX),
  [IsActive] BIT DEFAULT 1,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([ParentLocationId]) REFERENCES [Locations]([LocationId])
);
```
```
CREATE TABLE [Crops] (
  [CropId] INT IDENTITY(1,1) PRIMARY KEY,
  [Name] NVARCHAR(255) NOT NULL,
  [ScientificName] NVARCHAR(255),
  [Category] NVARCHAR(100) NOT NULL,
  [Description] NVARCHAR(MAX),
  [GrowingConditions] NVARCHAR(MAX),
  [Seasonality] NVARCHAR(100),
  [AvgGrowthPeriod] INT,
  [AvgYieldPerHectare] FLOAT,
  [MarketPrice] FLOAT,
  [IsActive] BIT DEFAULT 1,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME()
);

CREATE TABLE [Recommendations] (
  [RecommendationId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT NOT NULL,
  [CropId] INT NOT NULL,
  [LocationId] INT NOT NULL,
  [RecommendationType] NVARCHAR(50) NOT NULL,
  [Title] NVARCHAR(255) NOT NULL,
  [Description] NVARCHAR(MAX) NOT NULL,
  [Confidence] FLOAT DEFAULT 0.0,
  [Priority] NVARCHAR(20) DEFAULT 'MEDIUM',
  [Status] NVARCHAR(20) DEFAULT 'ACTIVE',
  [ValidFrom] DATETIME2 NOT NULL,
  [ValidTo] DATETIME2,
  [Metadata] NVARCHAR(MAX),
  [IsViewed] BIT DEFAULT 0,
  [ViewedAt] DATETIME2,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE,
  FOREIGN KEY ([CropId]) REFERENCES [Crops]([CropId]),
  FOREIGN KEY ([LocationId]) REFERENCES [Locations]([LocationId])
);
```
```
CREATE TABLE [Suppliers] (
  [SupplierId] INT IDENTITY(1,1) PRIMARY KEY,
  [Name] NVARCHAR(255) NOT NULL,
  [ContactPerson] NVARCHAR(255),
  [PhoneNumber] NVARCHAR(100) NOT NULL,
  [Email] NVARCHAR(100),
  [Address] NVARCHAR(255) NOT NULL,
  [LocationId] INT NOT NULL,
  [BusinessType] NVARCHAR(100) NOT NULL,
  [BusinessLicense] NVARCHAR(255),
  [Rating] FLOAT DEFAULT 0.0,
  [IsVerified] BIT DEFAULT 0,
  [IsActive] BIT DEFAULT 1,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([LocationId]) REFERENCES [Locations]([LocationId])
);

CREATE TABLE [SupplierCrops] (
  [SupplierCropId] INT IDENTITY(1,1) PRIMARY KEY,
  [SupplierId] INT NOT NULL,
  [CropId] INT NOT NULL,
  [ProductType] NVARCHAR(100) NOT NULL,
  [Price] FLOAT,
  [Unit] NVARCHAR(50),
  [Availability] BIT DEFAULT 1,
  [StockQuantity] INT,
  [Description] NVARCHAR(MAX),
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([SupplierId]) REFERENCES [Suppliers]([SupplierId]) ON DELETE CASCADE,
  FOREIGN KEY ([CropId]) REFERENCES [Crops]([CropId]),
  CONSTRAINT UQ_SupplierCropProduct UNIQUE ([SupplierId], [CropId], [ProductType])
);

CREATE TABLE [Feedback] (
  [FeedbackId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT NOT NULL,
  [RecommendationId] INT,
  [SupplierId] INT,
  [Type] NVARCHAR(50) NOT NULL,
  [Rating] INT,
  [Comment] NVARCHAR(MAX),
  [IsAnonymous] BIT DEFAULT 0,
  [Status] NVARCHAR(20) DEFAULT 'PENDING',
  [AdminResponse] NVARCHAR(MAX),
  [RespondedAt] DATETIME2,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE,
  FOREIGN KEY ([RecommendationId]) REFERENCES [Recommendations]([RecommendationId]),
  FOREIGN KEY ([SupplierId]) REFERENCES [Suppliers]([SupplierId])
);

```
```
CREATE TABLE [Notifications] (
  [NotificationId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT NOT NULL,
  [Type] NVARCHAR(50) NOT NULL,
  [Title] NVARCHAR(255) NOT NULL,
  [Message] NVARCHAR(MAX) NOT NULL,
  [Channel] NVARCHAR(20) DEFAULT 'SMS',
  [Status] NVARCHAR(20) DEFAULT 'PENDING',
  [ScheduledAt] DATETIME2,
  [SentAt] DATETIME2,
  [ReadAt] DATETIME2,
  [Metadata] NVARCHAR(MAX),
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE
);

CREATE TABLE [Subscriptions] (
  [SubscriptionId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT NOT NULL,
  [PlanType] NVARCHAR(50) NOT NULL,
  [Status] NVARCHAR(20) DEFAULT 'ACTIVE',
  [Amount] FLOAT NOT NULL,
  [Currency] NVARCHAR(10) DEFAULT 'NGN',
  [StartDate] DATETIME2 NOT NULL,
  [EndDate] DATETIME2 NOT NULL,
  [AutoRenew] BIT DEFAULT 1,
  [PaymentMethod] NVARCHAR(50),
  [TransactionId] NVARCHAR(100),
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE
);

CREATE TABLE [Analytics] (
  [AnalyticsId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT,
  [EventType] NVARCHAR(50) NOT NULL,
  [EventName] NVARCHAR(100) NOT NULL,
  [EventData] NVARCHAR(MAX),
  [SessionId] NVARCHAR(100),
  [IpAddress] NVARCHAR(50),
  [UserAgent] NVARCHAR(255),
  [Timestamp] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId])
);
```
```

CREATE TABLE [AuditLogs] (
  [AuditLogId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT,
  [AdminUserId] INT,
  [Action] NVARCHAR(100) NOT NULL,
  [Entity] NVARCHAR(100) NOT NULL,
  [EntityId] INT,
  [OldValues] NVARCHAR(MAX),
  [NewValues] NVARCHAR(MAX),
  [IpAddress] NVARCHAR(50),
  [UserAgent] NVARCHAR(255),
  [Timestamp] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]),
  FOREIGN KEY ([AdminUserId]) REFERENCES [Users]([UserId])
);

CREATE TABLE [Farms] (
  [FarmId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT NOT NULL,
  [Name] NVARCHAR(255) NOT NULL,
  [Location] NVARCHAR(255),
  [Size] FLOAT,
  [SoilType] NVARCHAR(100),
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE
);

CREATE TABLE [FarmAssets] (
  [FarmAssetId] INT IDENTITY(1,1) PRIMARY KEY,
  [FarmId] INT NOT NULL,
  [Type] NVARCHAR(100) NOT NULL,
  [Description] NVARCHAR(MAX),
  [PurchaseDate] DATETIME2,
  [Status] NVARCHAR(50),
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([FarmId]) REFERENCES [Farms]([FarmId]) ON DELETE CASCADE
);
```
```
CREATE TABLE [VendorProfiles] (
  [VendorProfileId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT UNIQUE,
  [BusinessName] NVARCHAR(255) NOT NULL,
  [BusinessType] NVARCHAR(100),
  [BusinessRegistration] NVARCHAR(100),
  [TaxId] NVARCHAR(100),
  [BusinessAddress] NVARCHAR(255),
  [BusinessDescription] NVARCHAR(MAX),
  [ServiceAreas] NVARCHAR(MAX),
  [OperatingHours] NVARCHAR(MAX),
  [Website] NVARCHAR(255),
  [BusinessLicense] NVARCHAR(255),
  [YearsInBusiness] INT,
  [EmployeeCount] INT,
  [DeliveryAvailable] BIT DEFAULT 0,
  [DeliveryRadius] FLOAT,
  [MinimumOrderAmount] FLOAT,
  [PaymentMethods] NVARCHAR(MAX),
  [SocialMedia] NVARCHAR(MAX),
  [Certifications] NVARCHAR(MAX),
  [IsActive] BIT DEFAULT 1,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE
);

CREATE TABLE [Products] (
  [ProductId] INT IDENTITY(1,1) PRIMARY KEY,
  [VendorProfileId] INT NOT NULL,
  [Name] NVARCHAR(255) NOT NULL,
  [Description] NVARCHAR(MAX),
  [Price] FLOAT NOT NULL,
  [IsActive] BIT DEFAULT 1,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([VendorProfileId]) REFERENCES [VendorProfiles]([VendorProfileId]) ON DELETE CASCADE
);

CREATE TABLE [Reviews] (
  [ReviewId] INT IDENTITY(1,1) PRIMARY KEY,
  [VendorProfileId] INT NOT NULL,
  [UserId] INT NOT NULL,
  [Rating] INT NOT NULL,
  [Comment] NVARCHAR(MAX),
  [IsPublic] BIT DEFAULT 1,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([VendorProfileId]) REFERENCES [VendorProfiles]([VendorProfileId]) ON DELETE CASCADE,
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE
);

```
```
CREATE TABLE [MarketplaceListings] (
  [MarketplaceListingId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT NOT NULL,
  [Title] NVARCHAR(255) NOT NULL,
  [Description] NVARCHAR(2048),
  [PublishedDate] DATETIME,
  [ListingTypeID] INT,
  [Price] FLOAT NOT NULL,
  [IsActive] BIT DEFAULT 1,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE
);

CREATE TABLE [Transactions] (
  [TransactionId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT NOT NULL,
  [Amount] FLOAT NOT NULL,
  [Currency] NVARCHAR(10) DEFAULT 'NGN',
  [Status] NVARCHAR(20) DEFAULT 'PENDING',
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE
);

CREATE TABLE [Tasks] (
  [TaskId] INT IDENTITY(1,1) PRIMARY KEY,
  [UserId] INT NOT NULL,
  [Title] NVARCHAR(255) NOT NULL,
  [Description] NVARCHAR(MAX),
  [Status] NVARCHAR(20) DEFAULT 'OPEN',
  [DueDate] DATETIME2,
  [CreatedDate] DATETIME2 DEFAULT SYSDATETIME(),
  [ModifiedDate] DATETIME2 DEFAULT SYSDATETIME(),
  FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]) ON DELETE CASCADE
);

CREATE TABLE [Role] (
    [RoleId] INT IDENTITY(1,1) PRIMARY KEY,
    [Name] NVARCHAR(50) UNIQUE NOT NULL,
    [Description] NVARCHAR(255)
);
```
```
CREATE TABLE [UserRole] (
    [UserId] INT NOT NULL,
    [RoleId] INT NOT NULL,
    [CreatedDate] DATETIME DEFAULT GETDATE(),
    PRIMARY KEY ([UserId], [RoleId]),
    FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId]),
    FOREIGN KEY ([RoleId]) REFERENCES [Role]([RoleId])
);

CREATE TABLE [Permission] (
    [PermissionId] INT IDENTITY(1,1) PRIMARY KEY,
    [Code] NVARCHAR(50) UNIQUE NOT NULL,            -- e.g. 'can_create_listing'
    [Name] NVARCHAR(100) NOT NULL,                  -- Human-friendly name
    [Description] NVARCHAR(255),
    [GroupName] NVARCHAR(100),                      -- e.g. 'Marketplace', 'Inventory'
    [Scope] NVARCHAR(50) DEFAULT 'Global',          -- 'Global', 'Farm', 'User', etc.
    [IsActive] BIT DEFAULT 1
);

CREATE TABLE [RolePermission] (
    [RoleId] INT NOT NULL,
    [PermissionId] INT NOT NULL,
    PRIMARY KEY ([RoleId], [PermissionId]),
    FOREIGN KEY ([RoleId]) REFERENCES [Role]([RoleId]),
    FOREIGN KEY ([PermissionId]) REFERENCES [Permission]([PermissionId])
);
```
```
CREATE TABLE [UserSession] (
    [SessionId] UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    [UserId] INT NOT NULL,
    [IPAddress] NVARCHAR(45),
    [DeviceInfo] NVARCHAR(255),
    [LoginTime] DATETIME DEFAULT GETDATE(),
    [LogoutTime] DATETIME,
    FOREIGN KEY ([UserId]) REFERENCES [Users]([UserId])
);
```