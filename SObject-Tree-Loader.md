# Configuring an Import Plan

A plan can combine record files and factories

```json
[
  {
    "sobjectName": "Account",
    "resolveRefs": true,
    "operationName": "Accounts_Import",
    "factories": ["MyBusinessRecordsFactory"]
  },
  {
    "sobjectName": "Contact",
    "resolveRefs": true,
    "operationName": "Contacts_Import",
    "files": ["Apex_Utils_Default_Contacts"]
  }
]
```

References can be "cross source", that is contacts in `Apex_Utils_Default_Contacts` can reference Accounts that were created by the `MyBusinessRecordsFactory`. This is mostly useful if you want to quickly create a number of generic records from a query, e.g. "one price in each currency per product" or "10 cases per account". More details in section [Record Factories](#Record-Factories).

## SObject Tree "Branch" Definition

- `sObjectName` (required):
- `bypassTriggers` - `true|false`: Disables all triggers from the trigger framework
- `resolveRefs` - `true|false` (references are always stored). Set this to false, if you want to ignore all lookup fields that use reference notation (e.g. "@AccountRef1")
- `files` (optional):
- `factories` (optional):

### Record Files
* Files are loaded as "prototypes" and not immediately resolved to sobject records
* The engine tries to resolve them at latest possible step, right before they are inserted

A record file follows the common syntax.

`attributes.type` is optional, but recommended.
`attributes.referenceId` is **required**.

```json
{
  "records": [
    {
      "attributes": {
        "type": "Asset",
        "referenceId": "StandardAsset1"
      },
      "AccountId": "@Starship",
      "ContactId": "@ContactRef1",
      "Name": "Test Asset 1"
    },
    {
      "attributes": {
        "type": "Asset",
        "referenceId": "StandardAsset2"
      },
      "AccountId": "@ColonialOne",
      "Name": "Test Asset 2"
    },
    {
      "attributes": {
        "type": "Asset",
        "referenceId": "StandardAsset3"
      },
      "AccountId": "@CloudNine",
      "Name": "Test Asset 3"
    }
  ]
}
```

### Record Factories
* A factory does not create prototypes. Instead, they create sobject records (with all limitations, e.g. you cannot set placeholders for ids)
* The records are resolved right before the **operation** is inserted - you have access to all records that were inserted in previous iterations via SOQL

Implementing the interface

```apex
public interface ISObjectTreeRecordsFactory {
    Map<String, SObject> getRecords(SObjectTreeLoader context);
}
```