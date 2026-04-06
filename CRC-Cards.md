# Domain

## Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain personal information (name, email, phone) | |
| Maintain role flags (isAdmin, isOrganizer) | |
| Maintain device identifier | |
| Maintain notification preferences | |

## EventDetail

| Responsibilities | Collaborators |
|------------------|---------------|
| Carry event data between Firestore and UI | |
| Expose all event fields via getters/setters | |
| Hold eventId assigned from Firestore | |

## ImageItem

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent an event poster image and its associated uploader | |
| Store image data and uploader information for use by the UI | |
| Provide image data when retrieved from storage | |
| Retrieve an event poster image using an event identifier | |
| Notify callers when image retrieval succeeds or fails | |

## Invitation

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent an invitation linking a user to an event | EventDetail |
| Store identifying information for an invitation | |
| Maintain the event associated with the invitation | EventDetail |
| Maintain the user associated with the invitation | Profile |
| Maintain the current status of the invitation | |
| Maintain timestamps for when the invitation was sent and when a response occurred | |

## Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a notification linked to a user and an event | Profile, EventDetail |
| Store identifying information for an notification | |
| Maintain the user associated with the notification | Profile |
| Maintain the event associated with the notification | EventDetail |
| Maintain the notification title and message | |
| Maintain notification sent time and read status | |
| Maintain notification status | |

## WaitlistEntrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent an entrant on an event waitlist | EventDetail |
| Store identifying information linking a user to an event | Profile |
| Maintain waitlist join time | |
| Maintain entrant geolocation data when required | 
| Maintain entrant waitlist status | |
| Provide entrant data for waitlist and lottery workflows | EventLotteryRepository |

## Comment

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a comment associated with an event | EventDetail |
| Store comment text, author information, and timestamp | Profile |
| Maintain report status information for moderation workflows | CommentRepository |
| Provide comment data for display in the UI | CommentAdapter |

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

## CSVService

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate CSV-formatted text representing lottery winner profiles | Profile |
| Extract profile names from lottery winner data for CSV output | Profile |
| Provide CSV data representing lottery winners for export | Profile |
| Store generated CSV data as a downloadable file | Profile |

# Repositories

## ProfileRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Create profile document in Firestore | Profile |
| Retrieve profile by UID from Firestore | Profile |
| Update existing profile in Firestore | Profile |
| Delete profile from Firestore | |

## EntrantHomeRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve all events from Firestore and notify caller via callback | EventDetail |

## EventDetailRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve a single event by event ID from Firestore and notify caller via callback | EventDetail |

## EventJoinRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Check whether a user has joined an event's waitlist | 
| Add user to event waitlist in Firestore | 
| Remove user from event waitlist in Firestore | 
| Notify caller of result via callback | 

## EventLotteryRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Run a lottery for a specific event | WaitlistEntrant |
| Select entrant candidates for lottery processing | EventDetail |
| Process selected entrants and update their status | Invitation |
| Support replacement selection when spaces reopen | WaitlistEntrant |
| Send winner invitations and not-chosen notifications | Notification |

## OrganizerEventsRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve all events by organizer UID from Firestore | EventDetail |
| Notify caller with event list via callback | EventDetail |

## CoOrganizerRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Check whether a user is a co organizer for an event | EventDetail |
| Add a user as a co organizer for an event | Profile |
| Search for eligible entrants to assign as co organizers | Profile |
| Send co organizer invitations to selected users | Notification |
| Manage co organizer assignment and invitation workflows | Invitation |

## InvitationRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve a pending invitation for a specific user | Invitation |
| Convert retrieved invitation data into Invitation domain objects | Invitation |
| Assign the Firestore document ID to the retrieved invitation | Invitation |
| Update an invitation to mark it as accepted or declined and record response time | Invitation |

## NotificationRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Send a notification and store it in Firestore | Notification |
| Retrieve notifications for a specific user from Firestore | Notification |
| Mark a notification as read in Firestore | Notification |
| Convert retrieved notification data into Notification domain objects | Notification |
| Notify caller when notification data is available | Notification |

## WaitlistRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve waitlist entrants for a specific event from Firestore | WaitlistEntrant |
| Update an entrant's waitlist status in Firestore | WaitlistEntrant |
| Count the number of entrants on an event waitlist | WaitlistEntrant |
| Provide waitlist data for event management workflows | EventDetail |

## CommentRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Add a comment | Comment |
| Retrieve comments for a specific event | Comment |
| Delete a comment | Comment |
| Report a comment for moderation workflows | Comment |
| Retrieve all comments for review and moderation workflows | Comment |
| Provide comment data for event discussion workflows | EventDetail |

## PrivateEventInvitationRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Search for entrants eligible for private event invitation | Profile |
| Send invitations to selected users for a private event | Invitation |
| Add invited users to a private event’s invited user list | EventDetail |
| Manage private event invitation workflows in Firestore | Notification |

# ViewModel

## EventViewModel

| Responsibilities | Collaborators |
|------------------|---------------|
| Share event creation data across creation fragments | |
| Hold LiveData for name, description, location, capacity | |
| Hold LiveData for event and registration dates | |
| Hold LiveData for poster URI and QR code data | |
|Hold LiveData for geolocation requirement | |

## EventFilterViewModel

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain filter state for event browsing (start date, end date, capacity) | EventDetail |
| Store and update filter values using LiveData	
| Provide filtered values to UI components for event listing | EventAdapter |
| Support setting filters using start date, end date, and capacity inputs	
| Clear all applied filters when requested	
| Provide helper methods to check if filters are active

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

## AdminBrowseEvents

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve all events for administrative browsing | Event |
| Convert retrieved event data into domain objects | Event |
| Maintain event data and corresponding IDs for display | Event |
| Provide event data to the adapter for list presentation | AdminEventAdapter |
| Trigger UI updates when the event list  changes | AdminEventAdapter|

## AdminBrowseImages

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve event poster image data for administrative browsing | ImageItem |
| Extract poster URL and associated event information from retrieved event data | ImageItem |
| Create ImageItem objects representing event poster images | ImageItem |
| Maintain lists of poster images and their corresponding event IDs for display | ImageItem  |
| Provide image data to ImageAdapter for presentation in a list | ImageAdapter| 
| Notify the adapter when the image list changes so the UI refreshes | ImageAdapter |

## AdminBrowseProfiles

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve all user profiles for administrative browsing | Profile |
| Convert retrieved profile data into Profile domain objects | Profile |
| Maintain lists of profiles and their corresponding IDs for display | Profile |
| Provide profile data to ProfileAdapter for presentation in a list | ProfileAdapter |
| Notify the adapter when the profile list changes so the UI refreshes | ProfileAdapter |

## AdminEventAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Bind Event data to RecyclerView list items for administrative browsing | Event |
| Display event title, organizer, and location information in each list item | Event |
| Provide event details and identifier when an admin selects the details action | Event |
| Package event information into a bundle for navigation to the event details screen | Event |

## AdminEventDetails

| Responsibilities | Collaborators |
|------------------|---------------|
| Receive event information passed from the event list screen | Event |
| Display detailed event information for administrative review | Event |
| Provide an action for administrators to remove an event | Event |
| Initiate deletion of the selected event from the system | Event |
| Navigate back after an event has been removed | AdminBrowseEvents | 

## AdminImageDetails

| Responsibilities | Collaborators |
|------------------|---------------|
| Receive image information passed from the image browsing screen | ImageItem |
| Display the selected event poster image for administrative review | ImageItem |
| Display information about who uploaded the image | ImageItem |
| Provide an administrative action to remove an event poster image | ImageItem |
| Return to the image browsing screen after the image is removed | AdminBrowseImages |

## AdminProfileDetails

| Responsibilities | Collaborators |
|------------------|---------------|
| Receive  and display profile information passed from the profile browsing screen | Profile |
| Display profile status and role information | Profile |
| Provide and initiate an administrative action to remove a user profile | Profile |
| Provide and initiate an administrative action to remove organizer privileges from a profile | Profile |
| Return to the profile browsing screen after profile changes | AdminBrowseProfiles |

## ImageAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Bind ImageItem data to list items for display in an image browsing list | ImageItem |
| Display preview images associated with events | ImageItem |
| Provide an action to view detailed information about a selected image | ImageItem |
| Package selected image information for navigation to the image details screen | ImageItem |
| Initiate navigation to the admin image details interface when an image is selected | AdminImageDetails |

## ProfileAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Bind Profile data to list items for administrative browsing | Profile |
| Display profile name and role information in each list item | Profile |
| Provide an action to view detailed information for a selected profile | Profile |
| Package selected profile information for navigation to the profile details screen | Profile |
| Initiate navigation to the admin profile details interface when a profile is selected | AdminProfileDetails |

## CommentAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Bind Comment data to a RecyclerView | Comment |
| Display comment text, author, and timestamp in the UI | Profile |
| Forward comment deletion and reporting actions from the UI | CommentRepository | 
| Update displayed comment data when the list changes	

## NotificationAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Bind Notification data to a RecyclerView | Notification |
| Display notification title, message, and status in the UI | Notification |
| Support updating the notification list when data changes | NotificationRepository |
| Format notification timestamps for display

## InviteEntrantAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Bind searchable entrant profile data to a RecyclerView | Profile |
| Display entrant information for invitation selection | Profile |
| Notify the UI when an entrant is selected for invitation | PrivateEventInvitationRepository |
| Update displayed entrant data when search results change |

## EntrantNameAdapter

| Responsibilities | Collaborators |
|------------------|---------------|
| Bind entrant profile names to a RecyclerView | Profile |
| Display entrant names in the UI | Profile |
| Update the displayed profile list when data changes