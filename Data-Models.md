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
