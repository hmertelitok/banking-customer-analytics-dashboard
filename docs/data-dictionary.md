# Data Dictionary

This document describes the main fields used in the Power BI customer and risk analysis report.

| Column                 | Description                                                   |
| ---------------------- | ------------------------------------------------------------- |
| Müşteri ID             | Unique customer identifier                                    |
| Yaş                    | Customer age                                                  |
| Yaş Grubu              | Age group derived from customer age                           |
| Eyalet                 | Customer location/state                                       |
| İş Sınıflandırması     | Customer job classification                                   |
| Eğitim Durumu          | Customer education level                                      |
| Medeni Durum           | Customer marital status                                       |
| Bakiye_Sayisal         | Numeric account balance value                                 |
| Kredi Temerrüdü        | Indicates whether the customer has credit default             |
| Konut Kredisi          | Indicates whether the customer has a housing loan             |
| Diğer Krediler         | Indicates whether the customer has other loans                |
| Önceki Kampanya Sonucu | Result of the previous marketing campaign                     |
| Kampanya_Basarili_Flag | Binary field used to calculate campaign success rate          |
| Risk Segmenti          | Customer risk segment derived from default and loan status    |
| Senaryo                | Default reduction scenario used for scenario planning         |
| Temerrüt Azalış Oranı  | Hypothetical default reduction rate used in scenario analysis |

## Notes

The dataset was prepared for a Power BI portfolio project. The report focuses on customer segmentation, campaign performance, credit default risk and scenario-based risk planning.
