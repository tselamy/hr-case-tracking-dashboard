# hr-case-tracking-dashboard
Power BI dashboard for HR case tracking: star-schema model, DAX measures, dynamic row-level security, and data-quality checks. Fictional data.

{
  "$schema": "https://developer.microsoft.com/json-schemas/sp/v2/tile-formatting.schema.json",
  "height": 175,
  "width": 254,
  "hideSelection": false,
  "formatter": {
    "elmType": "div",
    "attributes": {
      "class": "sp-card-container sp-card-container-noPadding"
    },
    "children": [
      {
        "elmType": "div",
        "attributes": {
          "class": "ms-bgColor-white sp-css-borderColor-neutralLight sp-card-borderHighlight sp-card-subContainer sp-card-subContainer-borderRadius"
        },
        "style": {
          "border-left": "=if([$Priority] == 'High', '4px solid #d13438', if([$Priority] == 'Low', '4px solid #8a8886', '4px solid #0078d4'))",
          "padding": "10px 12px",
          "box-sizing": "border-box",
          "display": "flex",
          "flex-direction": "column"
        },
        "children": [
          {
            "elmType": "div",
            "style": {
              "display": "flex",
              "justify-content": "space-between",
              "align-items": "center",
              "margin-bottom": "2px"
            },
            "children": [
              {
                "elmType": "span",
                "txtContent": "[$field_0]",
                "style": {
                  "font-size": "11px",
                  "font-weight": "600",
                  "color": "#605e5c"
                }
              },
              {
                "elmType": "span",
                "txtContent": "[$Release]",
                "style": {
                  "display": "=if([$Release] == '', 'none', 'inline-block')",
                  "font-size": "10px",
                  "font-weight": "600",
                  "padding": "1px 6px",
                  "border-radius": "3px",
                  "background-color": "=if([$Release] == 'R1', '#dff6dd', '#f3f2f1')",
                  "color": "=if([$Release] == 'R1', '#107c10', '#605e5c')"
                }
              }
            ]
          },
          {
            "elmType": "div",
            "txtContent": "[$Title]",
            "style": {
              "font-size": "14px",
              "font-weight": "600",
              "color": "#201f1e",
              "white-space": "normal",
              "margin-bottom": "8px",
              "line-height": "18px",
              "word-break": "normal",
              "overflow-wrap": "break-word"
            }
          },
          {
            "elmType": "div",
            "style": {
              "display": "flex",
              "flex-wrap": "wrap",
              "margin-bottom": "4px"
            },
            "children": [
              {
                "elmType": "span",
                "txtContent": "[$field_1]",
                "style": {
                  "display": "=if([$field_1] == '', 'none', 'inline-block')",
                  "font-size": "11px",
                  "padding": "2px 8px",
                  "border-radius": "10px",
                  "margin": "0 4px 4px 0",
                  "background-color": "#f3f2f1",
                  "color": "#323130"
                }
              },
              {
                "elmType": "span",
                "txtContent": "[$field_10]",
                "style": {
                  "display": "=if([$field_10] == '', 'none', 'inline-block')",
                  "font-size": "11px",
                  "padding": "2px 8px",
                  "border-radius": "10px",
                  "margin": "0 4px 4px 0",
                  "background-color": "=if([$field_10] == 'Needs a decision', '#fff4ce', if([$field_10] == 'Not defined yet', '#fde7e9', if([$field_10] == 'Validated', '#dff6dd', '#deecf9')))",
                  "color": "=if([$field_10] == 'Needs a decision', '#8a5300', if([$field_10] == 'Not defined yet', '#a4262c', if([$field_10] == 'Validated', '#107c10', '#004578')))"
                }
              }
            ]
          },
          {
            "elmType": "div",
            "txtContent": "='❓ ' + [$field_8]",
            "style": {
              "display": "=if([$field_8] == '', 'none', 'block')",
              "font-size": "11px",
              "color": "#8a5300",
              "margin-bottom": "6px",
              "white-space": "normal"
            }
          },
          {
            "elmType": "div",
            "style": {
              "border-top": "1px solid #edebe9",
              "margin": "2px 0 8px 0"
            }
          },
          {
            "elmType": "div",
            "style": {
              "display": "flex",
              "justify-content": "space-between",
              "align-items": "center"
            },
            "children": [
              {
                "elmType": "span",
                "txtContent": "=if([$AssignedTo.title] == '', 'Unassigned', [$AssignedTo.title])",
                "style": {
                  "font-size": "12px",
                  "color": "=if([$AssignedTo.title] == '', '#a19f9d', '#323130')"
                }
              },
              {
                "elmType": "div",
                "style": {
                  "display": "flex",
                  "align-items": "center"
                },
                "children": [
                  {
                    "elmType": "span",
                    "txtContent": "[$Sprint]",
                    "style": {
                      "display": "=if([$Sprint] == '', 'none', 'inline-block')",
                      "font-size": "11px",
                      "color": "#605e5c",
                      "margin-right": "6px"
                    }
                  },
                  {
                    "elmType": "span",
                    "txtContent": "[$Priority]",
                    "style": {
                      "display": "=if([$Priority] == '', 'none', 'inline-block')",
                      "font-size": "11px",
                      "padding": "2px 8px",
                      "border-radius": "10px",
                      "margin": "0",
                      "background-color": "=if([$Priority] == 'High', '#fde7e9', if([$Priority] == 'Low', '#f3f2f1', '#deecf9'))",
                      "color": "=if([$Priority] == 'High', '#a4262c', if([$Priority] == 'Low', '#605e5c', '#004578'))"
                    }
                  }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
