# hr-case-tracking-dashboard
Power BI dashboard for HR case tracking: star-schema model, DAX measures, dynamic row-level security, and data-quality checks. Fictional data.

let
    // Specialist NAME -> ID list, used only to convert Tyler names to IDs. Never loaded into the report.
    // Step 3 will switch this to the SharePoint "Specialist Map" list.
    Source = Excel.Workbook(File.Contents(LocalFolderPath & "ERLR_Reference.xlsx"), null, true),
    Sheet = Table.PromoteHeaders(Source{[Item = "Specialist_Map", Kind = "Sheet"]}[Data], [PromoteAllScalars = true]),
    Cols = Table.SelectColumns(Sheet, {"AssignedSpecialistID", "SpecialistName"}, MissingField.UseNull),
    Keyed = Table.TransformColumns(Cols, {
        {"SpecialistName", each if _ = null then null else Text.Lower(Text.Trim(Text.From(_))), type nullable text},
        {"AssignedSpecialistID", each if _ = null then null else Text.Trim(Text.From(_)), type nullable text}}),
    Result = Table.SelectRows(Keyed, each [SpecialistName] <> null and [SpecialistName] <> "")
in
    Result




    ...................................................................................

    let
    // 1) Take the NEWEST Tyler export file
    Latest = Stg_TylerFiles,
    File = if Table.IsEmpty(Latest)
           then error ("No Tyler export file found in '" & TylerExportsFolder & "'")
           else Latest{0},
    Raw = if Text.Lower(File[Extension]) = ".csv"
          then Table.PromoteHeaders(Csv.Document(File[Content], [Delimiter = ",", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]), [PromoteAllScalars = true])
          else Table.PromoteHeaders(Table.SelectRows(Excel.Workbook(File[Content], null, true), each [Kind] = "Sheet"){0}[Data], [PromoteAllScalars = true]),

    // 2) THE ONE RENAME + ALLOW-LIST TABLE. Dashboard column <- possible Tyler header names (first match wins, case ignored).
    //    If DOC's export uses different headers, ONLY edit this list.
    //    Columns not listed here (Employee, Bargaining Unit, notes, anything new) are NEVER loaded.
    ColumnMap = {
        {"CaseNumber",     {"Case Number"}},
        {"Bureau",         {"Bureau"}},
        {"CaseType",       {"Case type"}},
        {"TylerStatus",    {"Status"}},
        {"SpecialistName", {"Assigned Case Specialist"}},
        {"CoveringName",   {"Covering Case Specialist", "Covering Specialist"}},
        {"DateReported",   {"Reported on", "Date Reported"}},
        {"ProposalDate",   {"Proposal Date", "Proposal Issued", "Date Proposal Issued"}},
        {"ReplyDate",      {"Reply Date", "Reply Received", "Date of Reply"}},
        {"DecisionDate",   {"Decision Date", "Decided on", "Date of Decision"}},
        {"CloseDate",      {"Close Date", "Closed on", "Date Closed", "Closed Date"}},
        {"Outcome",        {"Outcome", "Disposition"}},
        {"TylerCaseAge",   {"Case Age"}}
    },
    Headers = Table.ColumnNames(Raw),
    Picked = Table.FromColumns(
        List.Transform(ColumnMap, (m) =>
            let found = List.First(List.Select(Headers, (h) => List.Contains(m{1}, h, Comparer.OrdinalIgnoreCase)), null)
            in if found = null then List.Repeat({null}, Table.RowCount(Raw)) else Table.Column(Raw, found)),
        List.Transform(ColumnMap, each _{0})),

    // 3) Clean text and blanks
    Trimmed = Table.TransformColumns(Picked, {}, each if _ is text then Text.Trim(_) else _),
    BlanksToNull = Table.ReplaceValue(Trimmed, "", null, Replacer.ReplaceValue, Table.ColumnNames(Trimmed)),

    // 4) Specialist NAMES -> IDs. Names are removed right after.
    Map = Stg_SpecialistNames,
    WithKeys = Table.AddColumn(Table.AddColumn(BlanksToNull,
        "AKey", each if [SpecialistName] = null then null else Text.Lower(Text.From([SpecialistName]))),
        "CKey", each if [CoveringName] = null then null else Text.Lower(Text.From([CoveringName]))),
    JoinAssigned = Table.ExpandTableColumn(Table.NestedJoin(WithKeys, {"AKey"}, Map, {"SpecialistName"}, "A", JoinKind.LeftOuter), "A", {"AssignedSpecialistID"}),
    JoinCovering = Table.ExpandTableColumn(Table.NestedJoin(JoinAssigned, {"CKey"}, Map, {"SpecialistName"}, "C", JoinKind.LeftOuter), "C", {"AssignedSpecialistID"}, {"CoveringSpecialistID"}),
    Flagged = Table.AddColumn(JoinCovering, "SpecialistNotMapped", each
        ([SpecialistName] <> null and [AssignedSpecialistID] = null) or ([CoveringName] <> null and [CoveringSpecialistID] = null), type logical),
    NoNames = Table.RemoveColumns(Flagged, {"SpecialistName", "CoveringName", "AKey", "CKey"}),

    // 5) Safe types: a bad or blank date becomes empty instead of breaking the refresh
    SafeDates = Table.TransformColumns(NoNames,
        List.Transform({"DateReported", "ProposalDate", "ReplyDate", "DecisionDate", "CloseDate"},
            (c) => {c, each try Date.From(_, "en-US") otherwise null, type nullable date})),
    SafeAge = Table.TransformColumns(SafeDates, {{"TylerCaseAge", each try Number.From(Text.Select(Text.From(_), {"0".."9"})) otherwise null, Int64.Type}}),
    Typed = Table.TransformColumnTypes(SafeAge, {
        {"CaseNumber", type text}, {"Bureau", type text}, {"CaseType", type text}, {"TylerStatus", type text},
        {"AssignedSpecialistID", type text}, {"CoveringSpecialistID", type text}, {"Outcome", type text},
        {"SpecialistNotMapped", type logical}})
in
    Typed




    ..........................................................................................................




    
