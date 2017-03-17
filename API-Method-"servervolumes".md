### Syntax
```C#
struct[] servervolumes()
```

Returns download volume statistics per news-server.

### Return value
This method returns an array of structures with following fields:
- **ServerID** (int) - ID of news server
- **DataTime** (int) - 
- **FirstDay** (int) - 
- **TotalSizeLo** (int) - 
- **TotalSizeHi** (int) - 
- **TotalSizeMB** (int) - 
- **CustomSizeLo** (int) - 
- **CustomSizeHi** (int) - 
- **CustomSizeMB** (int) - 
- **CustomTime** (int) - 
- **SecSlot** (int) - 
- **MinSlot** (int) - 
- **HourSlot** (int) - 
- **DaySlot** (int) - 
- **BytesPerSeconds** (struct[]) - See below
- **BytesPerMinutes** (struct[]) - See field "BytesPerSeconds" below
- **BytesPerHours** (struct[]) - See field "BytesPerSeconds" below
- **BytesPerDays** (struct[]) - See field "BytesPerSeconds" below

### Field BytesPerSeconds
Contains an array of structs with following fields:
- **SizeLo** (int) - 
- **SizeHi** (int) - 
- **SizeMB** (int) - 

