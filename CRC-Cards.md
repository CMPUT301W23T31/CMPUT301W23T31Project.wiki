Here are the CRC cards for the project scenario



| **QRCode** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Holds value of the barcode/code scanned | Camera |
| Is given a score by the system | Photo |
| A QR code is added to the system | Geolocation |
| The value of the QR code is hashed, and given to the system | Score |
| Shows up on the map for other users to see and investigate | Map |
| QR code can be found by a user on the map | Account |


| **PhoneCamera** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Take pictures of QR codes and surrounding area | QRCode |
| | Photo |


| **Photo** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Is the physical photo of the QR code or the location of the QR code in the world | Camera |
| Taken by Camera | QRCode |
| Photo of QR location can be saved to Account | Account |


| Geolocation | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Represents the latitude and longitude of a particular location | QRCode |
| Can be declined by the user if they do not want to keep the geolocation | Other User |
| Shows up on the map | Map |
| Holds location of other user's QR code scans | Account |
| | Photo |


| Score | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Represents different types of scores | QRCode |
| Get score from hash gathered from a QR code | Other User |
| Displayed on the map along with a QR code that has been scanned | Account |


| Other User | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Other users can interact with the user of the app | Account |
| Has the scores of the QR codes they have scanned | QRCode |
| Has the photos of the locations of QR's they have scanned | Score |
| | Photo |
| | Geolocation |
| | Map |


| Map | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Display and show locations of the QR codes | QRCode |
| Display the score corresponding to each QR code | Score |
| Shows the location of other users on the map | Geolocation |
| Displays the map interface, modelling the real world | Other User |


| Account | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Contain user information | QRCode |
| Have the scores of the QR codes the user has scanned | Photo |
| Have QR codes and their locations for the codes the user has scanned | Geolocation |
| | Score |


| System ||
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Scans images provided by the user | QRCode |
| Prompts the user for a photo of the location of the scanned QR code | Photo |
| Adds score of QR code scanned to the user account | Camera |
| Gets geolocation of the scanned QR code | Score |
| Interacts with user | Geolocation |
| | Account | 
| | Map |


