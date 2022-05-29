A Genesis3D .map is written in a non-readable way (binary). Because of that, it's very important that the data types are represented always in the same way. Genesis3D tools are meant only for Windows, so keep that in mind. Also the order has to be striclty used, the level compilers expects data writed in that way, otherwie it will fail or get bugged.

# Read order

| File Structure                                      |
|-----------------------------------------------------|
| File Header                                         |
| Entities (Worldspawn, point-sized and world-models) |
| Entity Type Definitions                             |

# Structures

## Header

| Data                     | Type | Description                                 |
|--------------------------|------|---------------------------------------------|
| Version                  | int  | Value by default is 1                       |
| File Tag or Magic Number | int  | Value by default is: `0x4642434E` or "NCFB" |
| Number of Entities       | int  | The number of entities is the sum of:       |
|                          |      | - World entity                              |
|                          |      | - Models                                    |
|                          |      | - Point-sized entities                      |
|                          |      | - Entity type definitions                   |

## Entity

| Data              | Type   | Description                                                           |
|-------------------|--------|-----------------------------------------------------------------------|
| Number of brushes | int    | Number of brushes of the entity. Point-sized entities don't have any. |
| Entity flags      | int    | 0 or 1. Only used to identify if an entity has motion data or not.    |
| Number of fields  | int    |                                                                       |
| Key               | String |                                                                       |
| Value             | String | 