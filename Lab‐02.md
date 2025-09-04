# PowerShell Basic Lab - 1

### `Objective:` Complete the commands to obtain the results given

### `Deliverables:` Take screenshot for every command returning the results as intended (showing full command)

***

## Part-1 Networking

## `Get IPv4 Address from Ethernet Interface`

```
(Get-NetIPAddress -AddressFamily  IPV4 | -Where-Object { ($_.InterfaceAlias -ilike "Ethernet 0") } ).IPAddress




















