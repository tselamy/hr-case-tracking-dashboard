concat(item()?['subject'], ' on ', formatDateTime(convertTimeZone(item()?['start'], 'UTC', 'Eastern Standard Time'), 'MMMM d'))
