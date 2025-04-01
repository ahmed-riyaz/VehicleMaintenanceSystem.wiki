# Database Schema

The Vehicle Maintenance System uses a relational database with the following schema:

## Core Tables

### Users
| Column | Type | Description |
|--------|------|-------------|
| user_id | NUMBER | Primary key |
| username | VARCHAR2(50) | Unique username |
| password_hash | VARCHAR2(256) | Hashed password |
| email | VARCHAR2(100) | User's email address |
| first_name | VARCHAR2(50) | User's first name |
| last_name | VARCHAR2(50) | User's last name |
| created_at | TIMESTAMP | Account creation time |
| last_login | TIMESTAMP | Last login time |

### Vehicles
| Column | Type | Description |
|--------|------|-------------|
| vehicle_id | NUMBER | Primary key |
| user_id | NUMBER | Foreign key to Users |
| make | VARCHAR2(50) | Vehicle manufacturer |
| model | VARCHAR2(50) | Vehicle model |
| year | NUMBER | Model year |
| vin | VARCHAR2(17) | Vehicle Identification Number |
| license_plate | VARCHAR2(20) | License plate number |
| purchase_date | DATE | Date of purchase |
| current_mileage | NUMBER | Current vehicle mileage |
| notes | CLOB | Additional notes |

### Maintenance_Records
| Column | Type | Description |
|--------|------|-------------|
| record_id | NUMBER | Primary key |
| vehicle_id | NUMBER | Foreign key to Vehicles |
| service_date | DATE | Date of service |
| service_type | VARCHAR2(100) | Type of maintenance |
| description | CLOB | Detailed description |
| cost | NUMBER(10,2) | Cost of service |
| mileage | NUMBER | Vehicle mileage at service |
| service_provider | VARCHAR2(100) | Shop or mechanic name |
| receipt_image | BLOB | Receipt image (optional) |

### Scheduled_Maintenance
| Column | Type | Description |
|--------|------|-------------|
| schedule_id | NUMBER | Primary key |
| vehicle_id | NUMBER | Foreign key to Vehicles |
| service_type | VARCHAR2(100) | Type of maintenance |
| due_date | DATE | Due date for maintenance |
| due_mileage | NUMBER | Mileage when service is due |
| is_completed | NUMBER(1) | 0=pending, 1=completed |
| completed_record_id | NUMBER | FK to Maintenance_Records if completed |
| notes | CLOB | Additional notes |

## Lookup Tables

### Service_Types
| Column | Type | Description |
|--------|------|-------------|
| type_id | NUMBER | Primary key |
| name | VARCHAR2(100) | Service type name |
| description | VARCHAR2(255) | Description of service type |
| typical_interval_months | NUMBER | Typical time between services |
| typical_interval_miles | NUMBER | Typical miles between services |

## Stored Procedures

The database includes several stored procedures:
- `PROC_ADD_VEHICLE` - Adds a new vehicle
- `PROC_ADD_MAINTENANCE_RECORD` - Adds a maintenance record
- `PROC_SCHEDULE_MAINTENANCE` - Schedules maintenance
- `PROC_COMPLETE_SCHEDULED_MAINTENANCE` - Marks scheduled maintenance as complete
- `PROC_GENERATE_MAINTENANCE_REPORT` - Generates maintenance reports

## Triggers

- `TRG_UPDATE_MILEAGE` - Updates vehicle mileage when new records are added
- `TRG_AUTO_SCHEDULE` - Automatically schedules next maintenance based on service type