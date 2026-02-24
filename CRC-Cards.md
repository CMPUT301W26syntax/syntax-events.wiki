# Domain

## Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store event details | |
| Maintain waitlist | WaitList |
| Maintain selected entrants | LotterySystem |
| Maintain enrolled attendees | |
| Manage registration period | |
| Track cancelled entrants | |
| Enforce geolocation requirement | GeolocationValidator |
| Track event status | |
| Generate QR code | QRCodeService |

## Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store name, email, phone | |
| Update personal information | |
| Delete profile data | |
| Store device based identity | |
| Manage notification preferences | NotificationService |

## WaitList

| Responsibilities | Collaborators |
|------------------|---------------|
| Store list of entrants | |
| Add entrant | Entrant |
| Remove entrant | Entrant |
| Track total count | |
| Provide eligible pool for draw | LotterySystem  |

## Invitation

| Responsibilities | Collaborators |
|------------------|---------------|
| Track status of invitation | |
| Link entrant to event when selected | Entrant <br> Event |
| Trigger enrollment when accepted | Enrollment <br> Event |

## Enrollment

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent confirmed participation | Event <br> Entrant |
| Enforce capacity rule | Event |
| Allow cancellation | Event <br> Invitation|

## SystemLog

| Responsibilities | Collaborators |
|------------------|---------------|
| Record notification history | NotificationService |
| Store administrative actions | Administrator |
| Provide log retrieval for admin to review | Administrator |


# Services

## LotterySystem

| Responsibilities | Collaborators |
|------------------|---------------|
| Randomly select entrants from waitlist | WaitList |
| Select specified number of entrants | WaitList |
| Handle redraw when someone declines or is cancelled | Event <br> WaitList |
| Ensure fairness of selection | |
| Record selection results | Event |

## NotificationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Send win notifications | Entrant <br> SystemLog |
| Send loss notifications | Entrant <br> SystemLog |
| Send organizer announcements | Entrant <br> SystemLog |
| Respect entrant notification preferences | Profile |
| Log all sent notifications | SystemLog|

## QRCodeService

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR code for event | Event |
| Decode scanned QR code | Event |
| Link QR code to event details | Event |

## ImageService

| Responsibilities | Collaborators |
|------------------|---------------|
| Upload event posters | Event |
| Update posters | Event |
| Store image preferences | |
| Delete images | Event |

## GeolocationValidator

| Responsibilities | Collaborators |
|------------------|---------------|
| Capture device location | Entrant |
| Validate location against event requirement | Event |
| Provide map data to organizer | Organizer |


# Actors

## Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Join wait list | Event <br> Waitlist |
| Leave wait list | WaitList <br> Event |
| Accept invitation | Event |
| Decline invitation |Event <br> LotterySystem |
| View event history | Event |
| Receive lottery notifications | NotificationService |

## Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create events | Event <br> QRCodeService <br> ImageService |
| Define registration period | Event |
| Enable/disable geolocation | Event <br> GeolocationValidator |
| View wait list | Event <br> WaitList|
| Trigger lottery draw | LotterySystem <br> Event |
| Draw replacement entrants | LotterySystem <br> Event |
| Cancel selected entrants | Event |
| Export final attendees list | Event |
| Send notifications | NotificationService |

## Administrator

| Responsibilities | Collaborators |
|------------------|---------------|
| Remove events | Event |
| Remove profiles | Profile |
| Remove organizers | Profle |
| Remove images | ImageService |
| Browse events/profiles/images | Event <br> Profile <br> ImageService|
| Review notification logs | SystemLog |