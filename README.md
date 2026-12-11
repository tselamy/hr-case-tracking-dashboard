and(contains(item(),'<!--S:Done|'),greaterOrEquals(last(split(item(),'|D:')),formatDateTime(addDays(convertTimeZone(utcNow(),'UTC','Eastern Standard Time'),-7),'yyyy-MM-dd')))
