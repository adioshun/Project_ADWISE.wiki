# Reading Real-Time Data

> Resource : www.obdsol.com

## Connect to the Tester

ELM327 v1.3a

## Set/verify the Protocol
AT SP 0
AT DP

## Get Inofrmation 
010C # Get RPM = Real-time parameters are accessed through `Mode 01` +  `Parameter ID 0C`

# OBD-II PIDs
Wikipedia

! Mode (hex) !! Description
|-
| align="center" | [[#Mode 01|<tt>01</tt>]] || Show current data 
|-
| align="center" | [[#Mode 02|<tt>02</tt>]] || Show freeze frame data
|-
| align="center" | [[#Mode 03|<tt>03</tt>]] || Show stored Diagnostic Trouble Codes
|-
| align="center" | [[#Mode 04|<tt>04</tt>]] || Clear Diagnostic Trouble Codes and stored values
|-
| align="center" | [[#Mode 05|<tt>05</tt>]] || Test results, oxygen sensor monitoring (non CAN only)
|-
| align="center" | <tt>06</tt> || Test results, other component/system monitoring (Test results, oxygen sensor monitoring for CAN only)
|-
| align="center" | <tt>07</tt> || Show pending Diagnostic Trouble Codes (detected during current or last driving cycle)
|-
| align="center" | <tt>08</tt> || Control operation of on-board component/system
|-
| align="center" | [[#Mode 09|<tt>09</tt>]] || Request vehicle information
|-
| align="center" | <tt>0A</tt> || Permanent [[Diagnostic Trouble Code]]s (DTCs) (Cleared DTCs)
|