# hr-case-tracking-dashboard
----------------------------------------------------------------------------------------------------------------
let
    Source   = Excel.Workbook(Stg_TylerFiles{0}[Content], null, true),
    Sheet    = Table.SelectRows(Source, each [Kind] = "Sheet"){0}[Data],
    Promoted = Table.PromoteHeaders(Sheet, [PromoteAllScalars = true]),
    Kept     = Table.SelectColumns(Promoted, {"Case Number", "Bureau", "Case Type", "Status", "Specialist Email", "Covering Specialist Email", "Reported On", "Proposal Date", "Reply Date", "Decision Date", "Closed Date", "Outcome", "Case Age"}, MissingField.UseNull),
    Renamed  = Table.RenameColumns(Kept, {{"Case Number", "CaseNumber"}, {"Case Type", "CaseType"}, {"Status", "TylerStatus"}, {"Specialist Email", "SpecialistEmail"}, {"Covering Specialist Email", "CoveringEmail"}, {"Reported On", "DateReported"}, {"Proposal Date", "ProposalDate"}, {"Reply Date", "ReplyDate"}, {"Decision Date", "DecisionDate"}, {"Closed Date", "CloseDate"}, {"Case Age", "TylerCaseAge"}}),
    Lowered  = Table.TransformColumns(Renamed, {{"SpecialistEmail", Text.Lower, type text}, {"CoveringEmail", Text.Lower, type text}}),
    Typed    = Table.TransformColumnTypes(Lowered, {{"CaseNumber", type text}, {"Bureau", type text}, {"CaseType", type text}, {"TylerStatus", type text}, {"DateReported", type date}, {"ProposalDate", type date}, {"ReplyDate", type date}, {"DecisionDate", type date}, {"CloseDate", type date}, {"Outcome", type text}, {"TylerCaseAge", Int64.Type}}, "en-US")
in
    Typed



    
