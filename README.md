UpdateType eq 'Action Needed' and ActionStatus eq 'Open'

UpdateType ne 'Action Needed' and Created ge '@{formatDateTime(addDays(utcNow(), -7), 'yyyy-MM-ddTHH:mm:ssZ')}'
