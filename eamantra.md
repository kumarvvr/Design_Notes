# EAMANTRA Data Design

## Requirements of the Backend and User

### Core Data Model & Structure

1. System is a collection of Assets, which represent real-world systems / equipements / processess / inventory / more
2. Each Asset is of a asset_type
3. Each asset_type has a predetermined set of records.
4. Each record has a record_type
5. Each record_type has a predetermined set of fields. 
6. Fields are fundamental units data containers. Different field types contain different types of data.

### Core App Model & Structure

1. Users can create and maintain a heirarchy of assets. 
2. Users can modify or add (but only deactivate in place of delete) records as part of a given asset.
3. Some records are not editable by the user and are permanent as part of the asset. Only the records values can be updated.
4. Records are to store their updates as history.
5. Records can cause events to be triggered.
6. Some records require authorization for insertion into the database.
7. Some records need authorization for updates.
