# Domain

## Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain personal information (name, email, phone) | |
| Maintain role flags (isEntrant, isOrganizer) | |
| Maintain device identifier | |
| Maintain notification preferences | |

## EventDetail

| Responsibilities | Collaborators |
|------------------|---------------|
| Carry event data between Firestore and UI | |
| Expose all event fields via getters/setters | |
| Hold eventId assigned from Firestore | |


# Services

## AuthenticationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Sign in user anonymously via Firebase | |
| Return current user ID | |
| Sign out current user | |
| Notify caller of result via callback | |

## QRCodeService

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR code bitmap from event ID | |
| Decode QR code bitmap back to string | |


# Repositories

## ProfileRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Create profile document in Firestore | Profile |
| Retrieve profile by UID from Firestore | Profile |
| Update existing profile in Firestore | Profile |
| Delete profile from Firestore | Profile |

## EntrantHomeRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve all events from Firestore | EventDetail |
| Notify caller with event list via callback | EventDetail |

## EventDetailRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve a single event by event ID from Firestore | EventDetail |
| Notify caller with loaded event via callback | EventDetail |

## EventJoinRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Check whether a user has joined an event's waitlist | |
| Add user to event waitlist in Firestore | |
| Remove user from event waitlist in Firestore | |
| Notify caller of result via callback | |

## OrganizerEventsRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve all events by organizer UID from Firestore | EventDetail |
| Notify caller with event list via callback | EventDetail |


# ViewModel

## EventViewModel

| Responsibilities | Collaborators |
|------------------|---------------|
| Share event creation data across creation fragments | |
| Hold LiveData for name, description, location, capacity | |
| Hold LiveData for event and registration dates | |
| Hold LiveData for poster URI and QR code data | |


# UI

## HomeBar

| Responsibilities | Collaborators |
|------------------|---------------|
| Provide shared navigation bar setup for all fragments | |
| Navigate to Home, User, QR Scanner, Notifications on tap | |

## EventAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Bind EventDetail list to a RecyclerView | EventDetail |
| Display event name and poster image per item | |
| Notify listener on item click | |
| Update displayed list when data changes | |