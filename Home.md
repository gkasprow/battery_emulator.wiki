This is an attempt to build solid HW for cool [battery emulator project](https://github.com/dalathegreat/Battery-Emulator)
I built HW using Arduino boards, but they aren't reliable.

The HW I designed has the following features:
- it fits in an IP65 enclosure with lid and connector compartment (FIBOX PC 17/16-FC3, there are also other compatible enclosures from other vendors)
- it supports both individual wires and LAN cables connection to the battery and inverter
- both CAN and RS485 routed to the inverter
- 230V input - industrial grade AC/DC converter; overvoltage protection
- 12V lead acid battery charger
- 5V converter for Liligo board
- optional relay for 12V IGN (a daily reboot of battery BMS)
- relay EMI protection (TVS) that breaks CAN communication when using LAN cables
- protection against lead-acid battery discharge below 10V
- modular screw connectors that enable quick disconnect



![](https://private-user-images.githubusercontent.com/4325054/328022349-9a60c75f-a068-48b0-9ebd-ca75f466048b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQ5MTcyNTIsIm5iZiI6MTcxNDkxNjk1MiwicGF0aCI6Ii80MzI1MDU0LzMyODAyMjM0OS05YTYwYzc1Zi1hMDY4LTQ4YjAtOWViZC1jYTc1ZjQ2NjA0OGIucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDUwNSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA1MDVUMTM0OTEyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9YWZmMTNjZWU2YjhhNTI3Mjk0ZjQ2MDJlNGM1ZjE1MjcwZDA4Y2ViYTUzZGJlNmY1NzExNzhlZmMzMGQxOTA2ZiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.G-Eg0QB8-rrGrdWJfP06KKXbwQVlqGy43puEIB1SXzY)

