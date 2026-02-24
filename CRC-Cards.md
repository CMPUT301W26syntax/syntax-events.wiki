# Domain

## Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain event attributes | |
| Maintain associated waitlist | WaitList |
| Maintain selected invitations| LotterySystem |
| Maintain confirmed enrollments | Enrollment |
| Determine whether registration is open | |
| Maintain cancelled invitations | Invitation |
| Enforce geolocation requirement | GeolocationValidator |
| Determine event status | Enrollment |
| Request QR code generation | QRCodeService |

## Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain personal information | |
| Update personal information | |
| Delete profile | |
| Maintain device identifier | |
| Manage notification preferences | NotificationService |

## WaitList

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain list of entrants | |
| Add entrant | Event <br> Entrant |
| Remove entrant | Event <br> Entrant |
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
| Record administrative actions | Administrator |
| Provide logs for admin to review | Administrator |


# Services

## LotterySystem

| Responsibilities | Collaborators |
|------------------|---------------|
| Randomly select entrants from waitlist | WaitList |
| Select specified number of entrants | WaitList |
| Handle replacement draw when someone declines or is cancelled | Event <br> WaitList |
| Ensure fairness of selection | |
| Record selection results and create invitations | Event <br> Invitation |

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
| Associate poster image with event | Event |
| Replace poster image | Event |
| Remove poster image | Event |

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
| Accept invitation | Invitation |
| Decline invitation |Invitation |
| View event history | Event <br> Invitation |
| Receive lottery notifications | NotificationService |

## Organizer

| Responsibilities | Collaborators |
|------------------|---------------|
| Create and configure events | Event <br> QRCodeService <br> ImageService |
| Define registration period | Event |
| Enable/disable geolocation | Event <br> GeolocationValidator |
| View wait list | Event <br> WaitList|
| Trigger lottery draw | LotterySystem <br> Event |
| Draw replacement entrants | LotterySystem <br> Event |
| Cancel selected entrants or invitation | Enrollment <br> Invitation |
| Export final attendees list | Enrollment |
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