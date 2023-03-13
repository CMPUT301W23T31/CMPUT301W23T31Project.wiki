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
| Has a hash that indicates the hash of the QR code scanned which can be accessed in the database||

| **AccountsCollection** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Allows a connection to the database collection of Accounts||
| Allows the user to add Accounts to the Accounts Collection in the Database||

| **CommentsCollection** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Allows a connection to the database collection of Comments||
| Allows the user to add Comments to the Comments Collection in the Database||
| Has a docId that represents the ID of the Comments in the Database||

| **PlayerInfoCollection** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Allows a connection to the database collection of PlayerInfo||
| Allows the user to add game related Player information such as score, count to the PlayerInfo Collection in the Database||

| **QRPlayerScans** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Allows a connection to the database collection of PlayerScans||
| Allows the user to add Player scans to the PlayerScans Collection in the Database||
