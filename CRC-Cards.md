# CRC Cards

## Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Join wait list | Event <br> Waitlist |
| Leave wait list | WaitList |
| Accept invitation | LotterySystem |
| Decline invitation | NotificationService |
| View event history |  |
| Receive lottery notifications |  |

## Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create events | Event |
| Define registration period | WaitList |
| Enable/disable geolocation | LotterySystem |
| View wait list | NotificationService |
| Trigger lottery draw | QRCodeService |
| Draw replacement entrants | ImageService |
| Cancel selected entrants |  |
| Export final attendees list |  |
| Send notifications |  |

## Administrator

| Responsibilities | Collaborators |
|------------------|---------------|
| Remove events | Event |
| Remove profiles | Profile |
| Remove organizers | ImageService |
| Remove images | NotificationService |
| Browse events/profiles/images | SystemLog |
| Review notification logs | |
| Generate event QR code | |
| Enforce geolocation requirement | |
| Track event status | |

## Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store event details | Organizer |
| Maintain waitlist | WaitList |
| Maintain selected entrants | LotterySystem |
| Maintain enrolled attendees | QRCodeService |
| Manage registration period | ImageService |
| Track cancelled entrants | GeolocationValidator |
| Enforce geolocation requirement | NotificationService |
| Track event status | |
| Generate QR code | |

## WaitList

| Responsibilities | Collaborators |
|------------------|---------------|
| Store list of entrants | Entrant |
| Add entrant | Event |
| Remove entrant | LotterySystem |
| Track total count | |
| Provide eligible pool for draw | |

## SystemLog

| Responsibilities | Collaborators |
|------------------|---------------|
| Record notification history | NotificationService |
| Store administrative actions | Administrator |
| Provide log retrieval for admin to review | |

## LotterySystem

| Responsibilities | Collaborators |
|------------------|---------------|
| Randomly select entrants from waitlist | WaitList |
| Select specified number of entrants | Entrant |
| Handle redraw when someone declines or is cancelled | Event |
| Ensure fairness of selection | NotificationService |
| Record selection results | |

## NotificationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Send win notifications | SystemLog |
| Send loss notifications | Event |
| Send organizer announcements | |
| Respect entrant notification preferences | |
| Log all sent notifications | |

## Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store name, email, phone | NotificationService |
| Update personal information | Event |
| Delete profile data | WaitingList |
| Store device based identity | LotterySystem |
| Manage notification preferences | Organizer |

## QRCodeService

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR code for event | Event |
| Decode scanned QR code | |
| Link QR code to event details | |

## ImageService

| Responsibilities | Collaborators |
|------------------|---------------|
| Upload event posters | Event |
| Update posters | Administrator |
| Store image preferences | |
| Delete images | |

## GeolocationValidator

| Responsibilities | Collaborators |
|------------------|---------------|
| Capture device location | Event|
| Validate location against event requirement | Entrant|
| Provide map data to organizer | |