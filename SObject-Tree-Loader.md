# Configuring an Import Plan

## SObject Tree "Branch" Definition

### Record Files
* Files are loaded as "prototypes" and not immediately resolved to sobject records
* The engine tries to resolve them at latest possible step, right before they are inserted

### Record Factories
* A factory does not create prototypes. Instead, they create sobject records (with all limitations, e.g. you cannot set placeholders for ids)
* The records are resolved right before the **operation** is inserted - you have access to all records that were inserted in previous iterations via SOQL

Implementing the interface

```apex
public interface ISObjectTreeRecordsFactory {
    Map<String, SObject> getRecords(SObjectTreeLoader context);
}
```