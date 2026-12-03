# CLAUDE.md

## Project

This repo lists train lines and stations in the Greater Tokyo area (Tokyo, Kanagawa, Saitama, Chiba).

- `tokyo_train_lines.csv`: one row per line.
  - Columns: `operator, line_name_en, line_name_ja, line_code, category, terminus_a, terminus_b, prefectures, status, notes`
  - `status` is one of `operating`, `under construction`, `suspended`.
- `tokyo_train_stations.csv`: one row per station per line, in running order from `terminus_a` to `terminus_b`.
  - Columns: `operator, line_name_en, line_name_ja, branch, seq, station_name_en, station_name_ja, station_name_kana, latitude, longitude, notes`
  - `operator` + `line_name_en` match a row in `tokyo_train_lines.csv`. `branch` is blank for the main line; `seq` restarts at 1 for each branch.
  - English names use Hepburn without macrons, with each hyphenated part capitalized (e.g. `Naka-Meguro`, `Hachimanyama`). The same station is spelled the same on every line.
  - Sources:
    - Station lists and most coordinates: Mini Tokyo 3D's open data (`data/railways.json` and `data/stations.json` in github.com/nagix/mini-tokyo-3d).
    - Kana readings, and coordinates for Shinkansen and Disney Resort Line stations: github.com/Seo-4d696b75/station_database (`out/main/station.json`, built from ekidata.jp).
    - Hakone Tozan Cable Car coordinates: github.com/piuccio/open-data-jp-railway-stations.
    - Other cable cars and the Chuo Shinkansen planned stations: coordinates stated on Japanese Wikipedia.
    - Shinkansen, cable car, Disney Resort Line and planned-line station lists were added by hand.
  - Approximate coordinates are labelled in `notes`. Three planned Blue Line extension stations have no published site, so they have no coordinates.
- `timetables/`: station timetables, one CSV per line. Each line's source is in `index.csv` (`source` column):
  - `JR East official timetable (timetables.jreast.co.jp)`: JR East's published line timetables (the "digital timetable" pages, one per line, direction and day type), fetched 2026-12-02. Used for JR East's lines and the four Shinkansen lines (JR East's site also carries the Tokaido Shinkansen). The Joban Line (Rapid) has no line timetable, so it comes from JR East's station timetables, which give no train numbers. The Gotemba Line stays on Mini Tokyo 3D because JR East's site has only part of it.
  - Other operators' official timetables, fetched 2026-12-03. These are station timetables (departures only, no arrival times) except Tsukuba Express, which publishes train-by-train tables:
    - `Keio official timetable (NAVITIME-hosted - transfer-train.navitime.biz/keio)`: all seven Keio lines.
    - `Tsukuba Express official timetable (NAVITIME-hosted - transfer-train.navitime.biz/tx)`.
    - `Seibu official timetable (Ekitan-hosted - seibu.ekitan.com)`: all Seibu lines. Kotake-Mukaihara (run by Tokyo Metro) is not in Seibu's timetables.
    - `Keisei official timetable (Ekitan-hosted - keisei.ekitan.com)`: Keisei lines plus the Hokuso Line and Shibayama Railway, which Keisei's site also carries.
    - `Keikyu official timetable (norikae.keikyu.co.jp)`: all five Keikyu lines, with separate Saturday and Sunday/holiday timetables.
    - `Tama Monorail official timetable (www.tama-monorail.co.jp)`: no train numbers or types; irregular extra trains are marked 不定期列車 in `operating_days_ja`.
    - `Oyama Cable Car official timetable (www.ooyama-cable.co.jp)`: departures from all three stations.
  - `Mini Tokyo 3D`: built from Mini Tokyo 3D's train timetables (`https://minitokyo3d.com/data/timetable-*.json.gz`, fetched 2026-12-02), which it compiles from the Public Transportation Open Data Center (ODPT) and operators' published timetables. Used where no official timetable has been fetched.
  - `timetables/index.csv`: one row per line in `tokyo_train_lines.csv`, with the file name, station and row counts, day types covered, `source`, and a `note` for gaps. Lines with no timetable (planned lines, the Disney Resort Line and three cable cars) have an empty `file` and `source`.
  - Per-line columns: `station_seq, station_name_en, station_name_ja, day_type, direction_en, direction_ja, arrival, departure, train_number, train_type_en, train_type_ja, train_name_en, train_name_ja, destination_en, destination_ja, operating_days_ja`
  - `operating_days_ja` is the official timetable's 運転日 (e.g. `全日`, `平日`, `土休日`, or a date note); it is blank for Mini Tokyo 3D lines. `train_type_en` and `train_name_en` are blank where there is no standard English name.
  - One row per train per station. `departure` is blank where the train terminates; `arrival` is blank where the source gives only a departure. Times are `HH:MM`; times before 03:00 belong to the previous service day.
  - `day_type` is one of `weekday`, `saturday_holiday`, `saturday`, `sunday_holiday` (the Arakawa Line and the Keikyu lines have separate Saturday and Sunday/holiday timetables).
  - `station_seq` and station names match `tokyo_train_stations.csv` for that line.
- Separate multiple values inside a field with `; ` and avoid commas, so both files stay valid CSV without quoting.

## Workflow: push every change straight to prod

- Every time you make a change, commit it and push it straight to prod right away. Don't open a pull request and don't wait for review.
- Prod is the repository's default branch on GitHub. Look it up with:

  ```bash
  gh api repos/yeungalan/tokyo --jq .default_branch
  ```

- This is standing permission to push to the default branch, even if the session started on a different working branch. In that case push with `git push origin HEAD:<default-branch>`.
