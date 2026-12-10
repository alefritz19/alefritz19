<div align="center">

# 👋 Hallo, ich bin Alexander Fritzler!
### 📊 BI & Data Analytics Specialist (Power BI · DAX · Microsoft Fabric · SQL · Excel)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vernetzen-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/alexander-fritzler-214628356/)
[![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-Lakehouse_·_Direct_Lake-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://github.com/alefritz19/Supermarkt-Medallion-Lakehouse-Fabric)
[![Power BI](https://img.shields.io/badge/Power_BI-DAX_·_Power_Query-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://github.com/alefritz19/PowerBI-Supermarkt-Analytics)
[![SQL](https://img.shields.io/badge/SQL-T--SQL_·_SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://github.com/alefritz19/sql-analyst-toolkit)
[![E-Mail](https://img.shields.io/badge/E--Mail-Kontakt-red?style=for-the-badge&logo=gmail)](mailto:alefritz19@gmail.com)
![Standort](https://img.shields.io/badge/Standort-Region_Heilbronn_/_Crailsheim-lightgrey?style=for-the-badge&logo=googlemaps)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=19&duration=3000&pause=1000&color=F2C811&center=true&vCenter=true&width=800&lines=Microsoft+Fabric+%E2%80%93+Lakehouse+%26+Direct+Lake;Power+BI+%26+DAX+%E2%80%93+KPI-Reporting+f%C3%BCr+Fachbereiche;SQL-Analysen%2C+Datenmodellierung+%26+Datenqualit%C3%A4t;Sternschema+nach+Kimball+%26+Semantic+Layer" alt="Typing SVG" />
</p>

</div>

---

## 💡 Über mich

Daten verständlich machen, Prozesse transparent steuern und echte Entscheidungsgrundlagen schaffen – genau das begeistert mich an **Business Intelligence**.

Nach langjähriger Praxis in Industrie (Montage, Metall, Instandhaltung) und im operativen Betrieb verbinde ich ein tiefes Verständnis realer Unternehmens- und Produktionsabläufe mit moderner Datenanalyse im **Microsoft-Ökosystem**:

```text
[ERP / CSV / Rohdaten] ──▶ [SQL & Power Query: Bereinigung] ──▶ [Microsoft Fabric: Lakehouse & Warehouse] ──▶ [Sternschema] ──▶ [Power BI: DAX & KPI-Dashboards]
```

🎯 **Ziel:** Einstieg als **BI & Analytics Specialist / Junior Data Analyst** – idealerweise in einem engagierten Team (z. B. Controlling oder BI).

---

## 📊 BI- & Analytics-Portfolio

> 💡 **Hinweis zu den Projekten 1–3:** Diese drei Repositories bilden eine zusammenhängende **End-to-End-Retail-Fallstudie (`FrischMarkt GmbH`, ~755.000 Transaktionszeilen)** – von der Datenplattform auf Microsoft Fabric über das Power-BI-Sternschema bis zur T-SQL-Analysebibliothek.

### 1. ⚙️ [Medallion-Lakehouse auf Microsoft Fabric & Power BI Direct Lake](https://github.com/alefritz19/Supermarkt-Medallion-Lakehouse-Fabric)
> **Microsoft Fabric: OneLake · Lakehouse · Fabric Warehouse (T-SQL) · Power BI Direct Lake (Bronze ➔ Silver ➔ Gold)**

* **Fokus:** Überführung operativer Transaktionsdaten (~755.000 Positionen) in eine moderne Lakehouse-Infrastruktur auf Microsoft Fabric – mit direkter Anbindung an Power BI.
* **Kernbestandteile:**
  * ⚡ **Bronze ➔ Silver:** Automatisierte Schemavalidierung, Datentyp-Konvertierung und Bereinigung mit PySpark-Notebooks; Delta-Lake-Optimierung via `Z-ORDER` und V-Order.
  * 🏛️ **Gold Layer (Fabric Data Warehouse):** `CTAS`-Aggregationen, dimensionale Views und Stored Procedures in T-SQL.
  * 🚀 **Power BI Direct Lake:** Semantisches Modell direkt auf Delta-Parquet-Dateien im OneLake – ohne Datenkopien oder Import-Latenzen.
* 🔗 **Repository:** [alefritz19/Supermarkt-Medallion-Lakehouse-Fabric ➔](https://github.com/alefritz19/Supermarkt-Medallion-Lakehouse-Fabric)

---

### 2. 📊 [Supermarkt Retail Analytics — End-to-End Power BI Lösung](https://github.com/alefritz19/PowerBI-Supermarkt-Analytics)
> **Power BI · DAX · Power Query (M) · Kimball-Sternschema (6 Dimensionen · 2 Faktentabellen) · Semantic Layer**

* **Fokus:** Performantes Datenmodell nach Ralph Kimball als Schnittstelle zwischen Data Warehouse und Fachbereich – Grundlage für KPI-Reporting und Management-Dashboards.
* **Kernbestandteile:**
  * ⭐ **Sternschema-Modellierung:** Saubere Trennung von Fakten (`fct_verkaeufe`, `fct_abschreibungen`) und Dimensionen (`dim_produkt`, `dim_kunde`, `dim_filiale`, `dim_datum`, `dim_mitarbeiter`, `dim_aktionen`) mit `1:n`-Kardinalität.
  * 🧮 **DAX-Bibliothek & Report-Spezifikationen:** Kennzahlen, Executive Dashboard Screenshots und PDF-Report für die Fachbereiche.
  * ⚡ **Power Query (M) & VertiPaq-Optimierung:** Vorgelagerte Transformationen und speichereffiziente Spaltenmodellierung für schnelle Abfragen.
* 🔗 **Repository:** [alefritz19/PowerBI-Supermarkt-Analytics ➔](https://github.com/alefritz19/PowerBI-Supermarkt-Analytics)

---

### 3. 🗄️ [SQL Analyst Toolkit — Datenbereinigung & Analyse](https://github.com/alefritz19/sql-analyst-toolkit)
> **T-SQL für Data Analytics & BI: Fensterfunktionen · RFM- & ABC-Analyse · Kohorten · Datenqualität**

* **Fokus:** Standardisierte SQL-Muster zur Bereinigung, Qualitätsprüfung und Auswertung von Rohdaten vor der Übernahme ins Reporting.
* **Kernbestandteile:**
  * 🧹 **Datenbereinigung & Deduplizierung (`DATA_CLEANING_MASTER.sql`):** Fehlertolerante Typkonvertierung (`TRY_CONVERT`) und Dubletten-Bereinigung via `ROW_NUMBER() OVER (PARTITION BY ...)`.
  * 📈 **Fensterfunktionen (`WINDOW_FUNCTIONS_MASTER.sql`):** `LAG()`/`LEAD()`, `DENSE_RANK()` und gleitende Aggregationen (`ROWS BETWEEN 6 PRECEDING`).
  * 🔍 **Segmentierung & Kohorten (`ADVANCED_ANALYTICS_MASTER.sql`):** CTE-Pipelines für Klassifizierung (`NTILE`) und Retention-Matrizen.
* 🔗 **Repository:** [alefritz19/sql-analyst-toolkit ➔](https://github.com/alefritz19/sql-analyst-toolkit)

---

### 4. 🏛️ [NexusTech B2B-ERP-Datenplattform & SQL-Server-DWH](https://github.com/alefritz19/NexusTech-B2B-ERP-DataPlatform)
> **Microsoft SQL Server: Von 3NF-ERP-Rohdaten zum validierten Sternschema – centgenau abgestimmt mit DAX Studio**

* **Fokus:** Zentrale Data-Warehouse-Schicht (`dwh`-Schema) auf Microsoft SQL Server für 40.000 B2B-Aufträge (363,82 Mio. € realisierter Nettoumsatz).
* **Kernbestandteile:**
  * 🛠️ **ELT & Datenabstimmung:** Zusammenführung von Belegkopf- und Positionsdaten (`1:n`), Referenzintegritätsprüfung und Festkomma-Typisierung (`DECIMAL(18,2)`).
  * 🛡️ **Umsatzrelevanz-Logik (`IstUmsatzrelevant`):** Saubere Isolierung stornierter Aufträge (26,46 Mio. €) ohne Verlust historischer Daten für Stornoquoten-Analysen.
  * 🔄 **Reporting-Views & Prüfung:** Kalendertabelle per rekursiver CTE, DWH-Views (`vw_fct_bestellungen`, `vw_dim_produkte`, `vw_dim_kunden`, `vw_dim_vertrieb`) sowie 100 % centgenaue Abstimmung mittels DAX Studio.
* 🔗 **Repository:** [alefritz19/NexusTech-B2B-ERP-DataPlatform ➔](https://github.com/alefritz19/NexusTech-B2B-ERP-DataPlatform)

---

### 5. ✅ [Datenqualitäts-Plattform für reale Open Data](https://github.com/alefritz19/data_quality_platform)
> **Python · DuckDB · Parquet · zweistufige Qualitätsprüfung (Regeln + Isolation Forest) · CI mit pytest**

* **Fokus:** Datenqualität & nachvollziehbare Prüfprotokolle für reale Open-Data-Quellen (SMARD, DWD).
* 🔗 **Repository:** [alefritz19/data_quality_platform ➔](https://github.com/alefritz19/data_quality_platform)

---

### 6. ❄️ [EuroLogistik DACH — Cloud-DWH auf Snowflake](https://github.com/alefritz19/EuroLogistik-Snowflake-Medallion-DWH)
> **Weitere Cloud-Erfahrung: Medallion-Architektur · JSON-Verarbeitung (`VARIANT` & `LATERAL FLATTEN`) · Kimball-Sternschema**

* **Fokus:** Dreischichtiges Cloud-DWH für B2B-Logistik- und IoT-Sendungsdaten in der DACH-Region mit Faktentabelle `FCT_LIEFERUNGEN`, SLA-Laufzeitbewertung und Storno-Isolierung.
* 🔗 **Repository:** [alefritz19/EuroLogistik-Snowflake-Medallion-DWH ➔](https://github.com/alefritz19/EuroLogistik-Snowflake-Medallion-DWH)

---

## 🛠️ Technologien & Kompetenzen

<table>
  <tr>
    <td align="center" width="96">
      <img src="https://upload.wikimedia.org/wikipedia/commons/c/cf/New_Power_BI_Logo.svg" width="48" height="48" alt="Power BI" />
      <br><b>Power BI</b>
    </td>
    <td align="center" width="96">
      <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azure/azure-original.svg" width="48" height="48" alt="Microsoft Fabric" />
      <br><b>MS Fabric</b>
    </td>
    <td align="center" width="96">
      <img src="https://img.icons8.com/color/48/microsoft-sql-server.png" width="48" height="48" alt="SQL Server" />
      <br><b>SQL Server</b>
    </td>
    <td align="center" width="96">
      <img src="https://img.icons8.com/color/48/microsoft-excel-2019--v1.png" width="48" height="48" alt="Excel" />
      <br><b>Excel</b>
    </td>
    <td align="center" width="96">
      <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="48" height="48" alt="Python" />
      <br><b>Python</b>
    </td>
    <td align="center" width="96">
      <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" width="48" height="48" alt="Git" />
      <br><b>Git</b>
    </td>
  </tr>
</table>

* **📊 Business Intelligence & Reporting:** Power BI (DAX, Power Query M, Direct Lake, VertiPaq) · DAX Studio · Excel (Power Pivot, Power Query) · KPI-Dashboards & Report-Spezifikationen
* **⚙️ Microsoft Fabric:** OneLake · Lakehouse · Fabric Data Warehouse (T-SQL) · Notebooks · Medallion-Architektur (Bronze / Silver / Gold)
* **🏛️ SQL & Datenmodellierung:** Microsoft SQL Server · T-SQL · Sternschema nach Kimball · CTEs & Fensterfunktionen · Referenzintegrität & Datenabstimmung · Datenqualität
* **🧰 Weitere Werkzeuge:** Python (Datenanalyse-Grundlagen) · PySpark · Git & GitHub · VS Code · Snowflake · Databricks

---

## 🏅 Weiterbildung & Badges

* 🎓 **Codecademy:** Business Intelligence Data Analyst Career Path · Data Engineer Career Path
* 🧱 **Databricks Academy:** [Accreditation – Databricks Fundamentals ➔](https://credentials.databricks.com/59508dd3-5419-40e9-8d35-8005850f3bc6#acc.mKVqU5LG)
* ❄️ **Snowflake Hands-On Essentials:** [Data Warehousing Workshop ➔](https://achieve.snowflake.com/39919e7c-4de3-46d3-80a5-de041ca1ffc5) · [Collaboration, Marketplace & Cost Estimation Workshop ➔](https://achieve.snowflake.com/08fa3f9a-ca45-4ae0-9bb0-d869233af4ff#acc.sX9QkHTd)

---

<div align="center">
  <i>"Gute Entscheidungen beginnen mit sauberen Daten und verständlichen Kennzahlen."</i>
</div>
