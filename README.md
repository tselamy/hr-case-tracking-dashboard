# hr-case-tracking-dashboard
----------------------------------------------------------------------------------------------------------------
{
  "$schema": "https://developer.microsoft.com/json-schemas/sp/v2/column-formatting.schema.json",
  "elmType": "div",
  "style": {
    "display": "flex",
    "align-items": "flex-start",
    "height": "100%"
  },
  "children": [
    {
      "elmType": "span",
      "txtContent": "@currentField",
      "style": {
        "display": "=if(@currentField == '', 'none', 'inline-block')",
        "white-space": "nowrap",
        "line-height": "18px",
        "padding": "2px 10px",
        "border-radius": "12px",
        "font-size": "12px",
        "font-weight": "600",
        "background-color": "=if(@currentField == 'Backlog', '#f3f2f1', if(@currentField == 'Ready', '#e8ebfa', if(@currentField == 'In Progress', '#deecf9', if(@currentField == 'Blocked', '#fde7e9', if(@currentField == 'Ready for Review', '#fff4ce', if(@currentField == 'Ready for Demo', '#f1e6fa', if(@currentField == 'Done', '#dff6dd', '')))))))",
        "color": "=if(@currentField == 'Backlog', '#323130', if(@currentField == 'Ready', '#3b3a9e', if(@currentField == 'In Progress', '#004578', if(@currentField == 'Blocked', '#a4262c', if(@currentField == 'Ready for Review', '#8a5300', if(@currentField == 'Ready for Demo', '#5c2e91', if(@currentField == 'Done', '#107c10', '')))))))"
      }
    }
  ]
}


    
