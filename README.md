# hr-case-tracking-dashboard
----------------------------------------------------------------------------------------------------------------
let
    Source   = Excel.Workbook(Stg_TylerFiles{0}[Content], null, true),
    Sheet    = Table.SelectRows(Source, each [Kind] = "Sheet"){0}[Data],
    Promoted = Table.PromoteHeaders(Sheet, [PromoteAllScalars = true]),
    Kept     = Table.SelectColumns(Promoted, {"Case Number", "Bureau", "Case type", "Status", "Specialist Email", "Reported on", "Decision Date", "Closed Date", "Outcome", "Case Age"}),
    Renamed  = Table.RenameColumns(Kept, {{"Case Number", "CaseNumber"}, {"Case type", "CaseType"}, {"Status", "TylerStatus"}, {"Specialist Email", "SpecialistEmail"}, {"Reported on", "DateReported"}, {"Decision Date", "DecisionDate"}, {"Closed Date", "CloseDate"}, {"Case Age", "TylerCaseAge"}}),
    Lowered  = Table.TransformColumns(Renamed, {{"SpecialistEmail", Text.Lower, type text}}),
    Typed    = Table.TransformColumnTypes(Lowered, {{"CaseNumber", type text}, {"Bureau", type text}, {"CaseType", type text}, {"TylerStatus", type text}, {"DateReported", type date}, {"DecisionDate", type date}, {"CloseDate", type date}, {"Outcome", type text}, {"TylerCaseAge", Int64.Type}}, "en-US")
in
    Typed



    
