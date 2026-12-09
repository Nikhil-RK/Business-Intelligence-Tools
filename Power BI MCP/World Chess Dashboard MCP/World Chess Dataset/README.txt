WORLD CHESS CHAMPIONSHIPS — POWER BI CSV PACKAGE

Scope
- Official Classical Open title records from 1886 onward.
- Official Women’s World Championship title credits from 1927 through 2025, including the FIDE-recognized 1937 Menchik–Graf title match.
- FIDE World Rapid and Blitz winner credits for documented editions only. Unheld years are not imputed.

Current grain
- Championship_Events contains 161 winner/event rows and 160 distinct competitions.
- One row represents one title credit. The shared 2024 Open Blitz title remains two winner rows, with one competition key.
- EventID is not unique for the 1993, 2000, and 2004 split-title records. The semantic model calculates CompetitionKey from EventID and TitleTrack, with a shared key for 2024 co-winners.
- The 1984 Open match remains a no-result event with a blank Winner.

Files
- Championship_Events.csv: Open and Women event/winner-credit records.
- Players.csv: name-based player dimension; exact birth dates and direct image URLs remain blank where not verified.
- TopChampions.csv: top-ten player profiles. The semantic model adds Rapid, Blitz, and combined-title calculations to these rows.
- Data_Dictionary.csv: field definitions and model-calculated fields.
- Data_Quality_and_Scope.csv: inclusion rules, known limits, and data-quality notes.
- Research_References.csv: source register prioritizing official FIDE sources.
- Source_Audit.csv: verified corrections and explicit unresolved coverage limits.

Important modelling notes
- Classical includes title matches, tournaments, knockout events, and historical title events; Rapid and Blitz are separate formats.
- Event counts use CompetitionKey. Player title totals use winner-credit rows so both 2024 co-champions receive credit.
- Open and Women are the division labels. Open is not presented as a male-exclusive category.
- Country fields may contain multiple semicolon-delimited hosts; distinct raw strings are not a normalized country count.
- FinalScore, ClassicalScore, TiebreakScore, Games, runner-up and ages remain blank unless supported by sources. The top-ten age values are approximate year-level calculations, not exact ages.
- No validated direct portrait URLs were available in the supplied player dimension; FIDE profile URLs are provided where available.
- Blank CSV fields import as null in Power BI.
