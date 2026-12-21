# DAX Measures: HR Attrition Dashboard

The table is named `HR_Data` (renamed in Power Query). `AttritionFlag` is a 0/1 column created in Power Query (1 = employee left).

## Core KPIs
```DAX
Total Employees = COUNTROWS(HR_Data)

Attrition Count = SUM(HR_Data[AttritionFlag])

Retained Employees = [Total Employees] - [Attrition Count]

Attrition % = DIVIDE([Attrition Count], [Total Employees], 0)
```
Expected results with no filters: 1470 employees, 237 attrition, 1233 retained, 16.12%.

## Overtime comparison
```DAX
Attrition % OverTime =
CALCULATE([Attrition %], HR_Data[OverTime] = "Yes")

Attrition % No OverTime =
CALCULATE([Attrition %], HR_Data[OverTime] = "No")
```

## Income and tenure
```DAX
Avg Monthly Income = AVERAGE(HR_Data[MonthlyIncome])

Avg Income Leavers =
CALCULATE(AVERAGE(HR_Data[MonthlyIncome]), HR_Data[Attrition] = "Yes")

Avg Income Stayers =
CALCULATE(AVERAGE(HR_Data[MonthlyIncome]), HR_Data[Attrition] = "No")

Avg Years at Company = AVERAGE(HR_Data[YearsAtCompany])
```

## Dynamic title (optional)
```DAX
Dashboard Subtitle =
"Attrition: " & FORMAT([Attrition %], "0.0%") &
" (" & [Attrition Count] & " of " & [Total Employees] & " employees)"
```
