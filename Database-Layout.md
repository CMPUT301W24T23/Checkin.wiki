Database Collections:

# Attendee:

Name

Homepage

Email

Phone

Geotracking : Boolean

Checkedin: Collection with the key as the Event ID and value as number of times they were checked in/out of

ProfilePicture : image as 64bit string

# Organizer:

Events : Collection (Array) of EventID

Geotracking : Boolean

QRCodes : Collection (Array) of QRCodeID

IsAdmin : Boolean

# Event:

Poster : Image encoded as 64bit string

Name

Details

OrganizerID : ID of organizer that created the event

Subscribers : array of attendees subscribed to receive notifications

CheckInList : array of attendees currently checked in

# Announcement:

Title

Message

# ProfilePictures:

UserID - who it belongs to

# Posters:

EventID - ID of event it's tied to

# QRCodes:

EventID - ID of event it's tied to

OrganizerID - ID of organizer that created it