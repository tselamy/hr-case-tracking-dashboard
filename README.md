if(equals(triggerBody()?['Status']?['Value'], 'Done'), formatDateTime(convertTimeZone(utcNow(), 'UTC', 'Eastern Standard Time'), 'yyyy-MM-dd'), null)
