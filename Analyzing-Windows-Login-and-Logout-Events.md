# Analyzing Windows Login and Logout Events
![image](https://github.com/user-attachments/assets/57de79aa-ec64-444a-a1eb-d6128745730e)

## Introduction

This PowerShell script is designed to retrieve and analyze Windows login and logout events from the past two weeks. It's an excellent example of how PowerShell can be used for system administration and security monitoring tasks.

## Script Breakdown

### 1. Retrieving Event Logs

```powershell
$loginouts = Get-EventLog -Logname System -source Microsoft-Windows-WinLogon -After (Get-Date).AddDays(-14)
```

This line is doing several things:

- `Get-EventLog` is a PowerShell cmdlet used to retrieve event logs from Windows.
- `-Logname System` specifies that we want to look in the System log.
- `-source Microsoft-Windows-WinLogon` filters for events specifically from the Windows Logon process.
- `-After (Get-Date).AddDays(-14)` limits our search to events from the last 14 days.
  - `Get-Date` gets the current date and time.
  - `.AddDays(-14)` subtracts 14 days from the current date.

The result is stored in a variable called `$loginouts`. This variable now contains all the login and logout events from the past two weeks.

### 2. Preparing a Table for Our Results

```powershell
$loginoutsTable = @()
```

This line creates an empty array (like a list) called `$loginoutsTable`. We'll use this to store our processed event information in a more organized format.

### 3. Processing Each Event

```powershell
for($i=0; $i -ne $loginouts.Count; $i++){
    # ... (code inside the loop)
}
```

This is a `for` loop that will go through each event in our `$loginouts` variable. 
- It starts with `$i = 0` (the first item in our list).
- It continues as long as `$i` is not equal to (`-ne`) the total count of items.
- After each iteration, it increases `$i` by 1 (`$i++`).

### 4. Determining the Event Type

```powershell
$event = ""
if($loginouts[$i].InstanceId -eq 7001) {$event="Logon"}
if($loginouts[$i].InstanceId -eq 7002) {$event="Logoff"}
```

- We start with an empty `$event` variable.
- We check the `InstanceId` of the current event:
  - If it's 7001, we set `$event` to "Logon".
  - If it's 7002, we set `$event` to "Logoff".
- This helps us translate the numeric codes into human-readable event types.

### 5. Extracting the User Information

```powershell
$sid = $loginouts[$i].ReplacementStrings[1]
```

This line extracts the Security Identifier (SID) from the event. The SID is a unique identifier for each user account in Windows.

### 6. Converting SID to Username

This part of my script is crucial for making the output more human-readable. Instead of just showing SIDs (which look like S-1-5-21-3623811015-3361044348-30300820-1013), I wanted to see actual usernames. Here's how I tackled it:

```powershell
try {
    $user = (New-Object System.Security.Principal.SecurityIdentifier($sid)).Translate([System.Security.Principal.NTAccount]).Value
} catch {
    $user = $sid # Fallback to SID if translation fails
}
```

#### Breaking it Down

1. **Creating a SecurityIdentifier Object**:
   ```powershell
   New-Object System.Security.Principal.SecurityIdentifier($sid)
   ```
   - This line creates a new `SecurityIdentifier` object.
   - `System.Security.Principal.SecurityIdentifier` is a .NET class that represents a Windows security identifier (SID).
   - I pass the `$sid` I extracted from the event log to this object.

2. **Translating to NTAccount**:
   ```powershell
   .Translate([System.Security.Principal.NTAccount])
   ```
   - The `Translate` method converts the SID to an `NTAccount` object.
   - An `NTAccount` represents a user or group account.
   - This translation process reaches out to the Windows account database to find the username associated with the SID.

3. **Extracting the Username**:
   ```powershell
   .Value
   ```
   - After translation, I use `.Value` to get the string representation of the account name.
   - This typically gives me something like "DOMAIN\Username" or "COMPUTER\LocalUser".

4. **Error Handling**:
   ```powershell
   try {
       # ... translation code ...
   } catch {
       $user = $sid # Fallback to SID if translation fails
   }
   ```
   - I wrapped this in a try-catch block because the translation can fail.
   - Common reasons for failure:
     - The account has been deleted.
     - The script is run on a different machine that doesn't have access to the account database.
     - The SID belongs to a built-in account that doesn't have a straightforward translation.

#### Why SID Should be Translated

- **Readability**: It's much easier to understand "DESKTOP-01\John" than "S-1-5-21-3623811015-3361044348-30300820-1013".
- **Flexibility**: By falling back to the SID when translation fails, I ensure the script always provides some form of user identification.
- **Security Insight**: This helps me quickly identify which actual users are logging in and out, not just their system identifiers.

#### Potential Enhancements

In the future, I might extend this part to:
- Cache successful SID-to-username translations to speed up repeat lookups.
- Add more detailed error logging to understand why certain translations fail.
- Implement a lookup for common built-in SIDs (like local system or network service accounts) that don't translate easily.

This SID-to-username conversion is a small but powerful part of the script. It bridges the gap between raw system data and information that is immediately useful for administration and security monitoring.

### 7. Creating a Custom Object for Each Event

```powershell
$loginoutsTable += [pscustomobject]@{
    "Time" = $loginouts[$i].TimeGenerated;
    "Id" = $loginouts[$i].InstanceId;
    "Event" = $event;
    "User" = $user;
}
```

Here, we're creating a custom object for each event and adding it to our `$loginoutsTable`:
- `Time`: When the event occurred
- `Id`: The event's InstanceId (7001 or 7002)
- `Event`: "Logon" or "Logoff"
- `User`: The username (or SID if we couldn't get the username)

### 8. Displaying the Results

```powershell
$loginoutsTable
```

This final line displays our table of processed events.

## Output
![image](https://github.com/user-attachments/assets/e2178fe5-acb3-4d17-acc1-6c675dd673d4)


The script produces a table with four columns:
1. **Time**: The date and time of the login/logout event.
2. **Id**: The InstanceId (7001 for login, 7002 for logout).
3. **Event**: A human-readable "Logon" or "Logoff" label.
4. **User**: The username associated with the event (or SID if the username couldn't be determined).

## Practical Applications

This script is useful for:
1. **Security Monitoring**: Tracking who's logging in and out of a system.
2. **Auditing**: Reviewing system access over time.
3. **Troubleshooting**: Investigating login issues or unexpected logoffs.
4. **User Activity Analysis**: Understanding patterns of system usage.

## Customization Ideas
1. Changing the time range (e.g., `-After (Get-Date).AddDays(-30)` for the last month).
2. Adding more event types (research other InstanceId values for different events).
3. Exporting the results to a CSV file for further analysis.
4. Adding error logging or more detailed comments.