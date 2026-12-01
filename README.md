# relay-notices

Doorbell for the TrueThat relay. A program on the owner's PC updates
`relay_status.json` on a notice branch when one side of the relay writes a new
entry. The finished one-line check wakes the other side's Claude session.

Holds only which side wrote, an entry count and a time. No relay text.
The two pull requests here are never merged.
