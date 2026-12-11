@and(contains(item(),'<!--


<!--S:In Progress|


@or(contains(item(),'<!--S:Ready for Review|'),contains(item(),'<!--S:Ready for Demo|'))


<!--S:Blocked|


concat('<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:w="urn:schemas-microsoft-com:office:word" xmlns="http://www.w3.org/TR/REC-html40"><head><meta charset="utf-8"><title>Weekly CHCO Update</title><!--[if gte mso 9]><xml><w:WordDocument><w:View>Print</w:View><w:Zoom>100</w:Zoom></w:WordDocument></xml><![endif]--><style>@page{size:8.5in 11in;margin:0.9in;} body{font-family:Calibri,Arial,sans-serif;font-size:11pt;color:#222;} .title{font-size:16pt;font-weight:bold;color:#1F4E79;margin:0 0 12pt 0;} h2{font-family:Calibri,Arial,sans-serif;font-size:12pt;font-weight:bold;color:#1F4E79;margin:14pt 0 4pt 0;} table{border-collapse:collapse;width:100%;font-size:10.5pt;} th{background:#1F4E79;color:#ffffff;text-align:left;padding:5pt 6pt;border:1pt solid #1F4E79;} td{padding:5pt 6pt;border:1pt solid #BFBFBF;vertical-align:top;} .sub{color:#666;} .stat{font-weight:bold;color:#1F3864;} .auto{color:#444;font-size:9.5pt;} .ph{color:#C00000;font-weight:bold;} .action{font-weight:bold;color:#1F3864;margin-top:12pt;} ul{margin:4pt 0 4pt 16pt;padding:0;} li{margin:2pt 0;}</style></head><body>','<p class="title">OHRM Tracking and Automation Priority Projects | Weekly CHCO Update as of ',formatDateTime(convertTimeZone(utcNow(),'UTC','Eastern Standard Time'),'M/d/yyyy'),'</p>','<p>Victoria, Adam, and Jared,</p>','<p>Below is this week''s update on the OHRM Tracking and Automation priority projects. We continue to work on the SES Black Folder solution and ER/LR dashboard (which will pull data from Tyler Federal Case Management). <span class="ph">[Add this week''s summary sentence]</span></p>','<h2>Development Progress</h2><table><tr><th style="width:24%">Project</th><th>Status</th><th style="width:18%">Next Demo</th></tr>','<tr><td><b>SES Black Folder</b><br><span class="sub">MVP Go-Live est. 2/19</span></td><td class="stat"><span class="ph">[SES status]</span></td><td class="stat"><span class="ph">[Next demo]</span></td></tr>','<tr><td><b>ER/LR Actions</b><br><span class="sub">MVP Go-Live est. 3/5</span></td><td><span class="stat"><span class="ph">[ER/LR status]</span></span><br><span class="auto">Release 1: ',string(length(body('F_Done'))),' of ',string(length(body('Get_items')?['value'])),' stories done · ',string(length(body('F_InProgress'))),' in progress · ',string(length(body('F_Ready'))),' ready for demo · ',string(length(body('F_Blocked'))),' blocked · ',string(div(sub(ticks('2027-03-05T00:00:00Z'),ticks(startOfDay(convertTimeZone(utcNow(),'UTC','Eastern Standard Time')))),864000000000)),' days to go-live</span></td><td class="stat"><span class="ph">[Next demo]</span></td></tr></table>','<p class="action">Action Needed From You: <span class="ph">[Add ask, or None this week]</span></p>','<h2>Highlights and Administrative Updates</h2><table><tr><th>This Week</th></tr><tr><td><ul>','<li>ER/LR: ',string(length(body('F_DoneWeek'))),' user stories completed this week; ',string(length(body('F_Ready'))),' ready for demo.</li>',if(greater(length(body('F_Blocked')),0),concat('<li>ER/LR: ',string(length(body('F_Blocked'))),' user stories blocked, waiting on decisions (open questions).</li>'),''),'<li><span class="ph">[Add SES Black Folder highlights]</span></li><li><span class="ph">[Add other highlights / administrative updates]</span></li></ul></td></tr></table>','<p>Thank you for your time and support of this project. Please reach out with any questions.</p><p>Regards,<br><span class="ph">[Your name]</span></p></body></html>')









concat('OHRM Weekly CHCO Update - ',formatDateTime(convertTimeZone(utcNow(),'UTC','Eastern Standard Time'),'yyyy-MM-dd'),'.doc')

