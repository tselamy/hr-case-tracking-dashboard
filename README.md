coalesce(item()?['Status']?['Value'], trim(' '))



coalesce(item()?[coalesce(items('For_each_project')?['EpicField'], 'Epic')]?['Value'], trim(' '))

coalesce(item()?['Title'], trim(' '))

if(empty(item()?['CompletedDate']), 0, int(formatDateTime(item()?['CompletedDate'], 'yyyyMMdd')))
