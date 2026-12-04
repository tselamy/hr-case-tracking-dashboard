# hr-case-tracking-dashboard
Power BI dashboard for HR case tracking: star-schema model, DAX measures, dynamic row-level security, and data-quality checks. Fictional data.

let
    // Lists Tyler export files from SharePoint (normal) or a local folder (testing). Newest first.
    Files =
        if DataSourceMode = "SharePoint" then
            SharePoint.Contents(SharePointSiteURL, [ApiVersion = 15]){[Name = TylerExportsFolder]}[Content]
        else
            Folder.Files(LocalFolderPath & TylerExportsFolder),
    // Only real export files (Excel or CSV). Skips temporary "~$" files Excel creates while a file is open.
    Usable = Table.SelectRows(Files, each
        List.Contains({".xlsx", ".xls", ".csv"}, Text.Lower([Extension]))
        and not Text.StartsWith([Name], "~$")),
    Newest = Table.Sort(Usable, {{"Date modified", Order.Descending}}),
    Result = Table.SelectColumns(Newest, {"Name", "Extension", "Date modified", "Content"})
in
    Result
