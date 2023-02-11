Here are the CRC cards for the project scenario



| **QRCode** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Hold value of barcode | Camera |
| Is given a score by the system | Photo |
| Added to system | Geolocation |
| Value of code is hashed, and given to system | Score |
| Show up on map | Map |
| To be found by a user | Account |


| **PhoneCamera** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Take pictures of QR codes and surrounding area | QRCode |
| | Photo |


| **Photo** | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Hold photo of QR code or location | Camera |
| Taken by Camera | QRCode |
| Saved to Account | Account |


| Geolocation | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Represent latitude and longitude | QRCode |
| Be declined | Other User |
| Be on map | Map |
| Show user locations | Account |
| | Photo |


| Score | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Hold different types of scores | QRCode |
| Get score from hash | Other User |
| Displayed on map | Account |


| Other User | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Interact with user | Account |
| Have scores | QRCode |
| Have photos | Score |
| | Photo |
| | Geolocation |
| | Map |


| Map | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Display and show location of QR code | QRCode |
| Display Score | Score |
| Show location of other users | Geolocation |
| Show map | Other User |


| Account | |
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Contain user information | QRCode |
| Have user scores | Photo |
| Have QR codes and their locations | Geolocation |
| | Score |


| System ||
| -- | -- |
| **Responsibilities** | **Collaborators** |
| Scan images | QRCode |
| Prompt for photo | Photo |
| Add scores | Camera |
| Get geolocation | Score |
| Interact with user | Geolocation |
| | Account | 
| | Map |


