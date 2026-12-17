{
  "$schema": "https://developer.microsoft.com/json-schemas/sp/v2/tile-formatting.schema.json",
  "height": 170,
  "width": 300,
  "hideSelection": false,
  "fillHorizontally": true,
  "formatter": {
    "elmType": "div",
    "attributes": { "class": "sp-card-container" },
    "style": { "padding": "6px", "box-sizing": "border-box", "width": "100%", "height": "100%" },
    "children": [
      {
        "elmType": "div",
        "customRowAction": { "action": "defaultClick" },
        "style": {
          "height": "100%", "box-sizing": "border-box", "padding": "14px 16px",
          "background-color": "#ffffff", "border-radius": "10px",
          "box-shadow": "0 1px 4px rgba(0,0,0,0.12)", "cursor": "pointer",
          "display": "flex", "flex-direction": "column",
          "border-left": "=if([$UpdateType] == 'Action Needed', '6px solid #d13438', if([$UpdateType] == 'Decision', '6px solid #8764b8', if([$UpdateType] == 'Admin', '6px solid #0078d4', '6px solid #107c10')))"
        },
        "children": [
          {
            "elmType": "div",
            "style": { "display": "flex", "justify-content": "space-between", "align-items": "center", "margin-bottom": "8px" },
            "children": [
              {
                "elmType": "span",
                "txtContent": "[$UpdateType]",
                "style": {
                  "font-size": "11px", "font-weight": "600", "padding": "2px 10px", "border-radius": "12px",
                  "background-color": "=if([$UpdateType] == 'Action Needed', '#fde7e9', if([$UpdateType] == 'Decision', '#f1e6fa', if([$UpdateType] == 'Admin', '#deecf9', '#dff6dd')))",
                  "color": "=if([$UpdateType] == 'Action Needed', '#a4262c', if([$UpdateType] == 'Decision', '#5c2e91', if([$UpdateType] == 'Admin', '#004578', '#107c10')))"
                }
              },
              {
                "elmType": "span",
                "txtContent": "=toLocaleDateString([$Created])",
                "style": { "font-size": "11px", "color": "#8a8886" }
              }
            ]
          },
          {
            "elmType": "div",
            "txtContent": "[$Title]",
            "style": {
              "font-size": "14px", "font-weight": "600", "color": "#201f1e", "line-height": "19px",
              "white-space": "normal", "overflow": "hidden", "flex-grow": "1"
            }
          },
          {
            "elmType": "div",
            "style": {
              "display": "=if([$UpdateType] == 'Action Needed', 'flex', 'none')",
              "justify-content": "space-between", "align-items": "center",
              "border-top": "1px solid #edebe9", "padding-top": "8px", "margin-top": "8px"
            },
            "children": [
              {
                "elmType": "span",
                "txtContent": "=if([$Owner] == '', 'No owner', '👤 ' + [$Owner])",
                "style": { "font-size": "12px", "color": "#323130" }
              },
              {
                "elmType": "span",
                "txtContent": "[$ActionStatus]",
                "style": {
                  "font-size": "11px", "font-weight": "600", "padding": "2px 10px", "border-radius": "12px",
                  "background-color": "=if([$ActionStatus] == 'Open', '#fff4ce', '#edebe9')",
                  "color": "=if([$ActionStatus] == 'Open', '#8a6100', '#605e5c')"
                }
              }
            ]
          }
        ]
      }
    ]
  }
}
