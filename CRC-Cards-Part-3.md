| **QRCode** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Has a hash, that is used to access the Database collection of QRCodes| |
| Has a score that represents the score of the QR Code| |
| Has a unique readable name | |
| The code's hash is also stored as a field in the PlayerScans collection in the database||

| **Player** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Has a unique username that is the unique ID of the Accounts/PlayerInfo database||
| Has a total count of all the QR Codes scanned by a player| |
| Has total score that stores the total score of all the scans of the player | |
| Has a rank that indicates the rank of the user in the game||
| Contains the score of the Highest and Lowest scoring QR Code||

| **Comment** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Has a username of the user who has commented||
| Has a comment String that represents the comment text| |
| Has a date that represents date of the comment| |
| Has a hash that indicates the hash of the QR code scanned||

