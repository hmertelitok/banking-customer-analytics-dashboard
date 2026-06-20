# DAX Measures

This document includes the key DAX measures and calculated columns used in the Power BI customer and risk analysis report.

## Customer Count

```DAX
Toplam Müşteri =
DISTINCTCOUNT('Tablo'[Müşteri ID])
```

## Total Balance

```DAX
Toplam Bakiye =
DIVIDE(
    SUM('Tablo'[Bakiye_Sayisal]),
    100
)
```

## Average Balance

```DAX
Ortalama Bakiye =
DIVIDE(
    AVERAGE('Tablo'[Bakiye_Sayisal]),
    100
)
```

## Campaign Success Rate

```DAX
Kampanya Başarı Oranı =
DIVIDE(
    SUM('Tablo'[Kampanya_Basarili_Flag]),
    [Toplam Müşteri]
)
```

## Credit Default Rate

```DAX
Kredi Temerrüt Oranı =
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT('Tablo'[Müşteri ID]),
        'Tablo'[Kredi Temerrüdü] = "Evet"
    ),
    DISTINCTCOUNT('Tablo'[Müşteri ID])
)
```

## Defaulted Customer Count

```DAX
Temerrütlü Müşteri =
CALCULATE(
    DISTINCTCOUNT('Tablo'[Müşteri ID]),
    'Tablo'[Kredi Temerrüdü] = "Evet"
)
```

## Age Group

```DAX
Yaş Grubu =
SWITCH(
    TRUE(),
    'Tablo'[Yaş] < 25, "18-24",
    'Tablo'[Yaş] < 30, "25-29",
    'Tablo'[Yaş] < 35, "30-34",
    'Tablo'[Yaş] < 40, "35-39",
    'Tablo'[Yaş] < 45, "40-44",
    'Tablo'[Yaş] < 50, "45-49",
    'Tablo'[Yaş] < 55, "50-54",
    'Tablo'[Yaş] < 60, "55-59",
    "60+"
)
```

## Risk Segment

```DAX
Risk Segmenti =
SWITCH(
    TRUE(),
    'Tablo'[Kredi Temerrüdü] = "Evet", "Yüksek Risk",
    'Tablo'[Konut Kredisi] = "Evet" || 'Tablo'[Diğer Krediler] = "Evet", "Orta Risk",
    "Düşük Risk"
)
```

## Scenario Table

```DAX
Senaryo =
DATATABLE(
    "Senaryo", STRING,
    "Temerrüt Azalış Oranı", DOUBLE,
    {
        {"Mevcut Durum", 0},
        {"Ilımlı İyileşme", 0.05},
        {"Orta İyileşme", 0.10},
        {"Agresif İyileşme", 0.15}
    }
)
```

## Short Scenario Label

```DAX
Senaryo Kısa =
SWITCH(
    'Senaryo'[Senaryo],
    "Mevcut Durum", "Mevcut",
    "Ilımlı İyileşme", "Ilımlı %5",
    "Orta İyileşme", "Orta %10",
    "Agresif İyileşme", "Agresif %15",
    'Senaryo'[Senaryo]
)
```

## Prevented Defaulted Customers

```DAX
Önlenen Temerrütlü Müşteri =
VAR AzalisOrani =
    SELECTEDVALUE('Senaryo'[Temerrüt Azalış Oranı], 0)
VAR MevcutTemerrutluMusteri =
    CALCULATE(
        DISTINCTCOUNT('Tablo'[Müşteri ID]),
        'Tablo'[Kredi Temerrüdü] = "Evet"
    )
RETURN
    ROUND(
        MevcutTemerrutluMusteri * AzalisOrani,
        0
    )
```
