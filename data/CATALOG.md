# Catálogo de dados

Gerado automaticamente em 2026-12-14 20:06 UTC a partir de `data/manifest/`. Não edite à mão.

## Fontes

| Fonte | Status | Última tentativa | Último sucesso | Observação |
|---|---|---|---|---|
| ddragon | ok | 2026-12-14T19:45:31+00:00 | 2026-12-14T19:45:31+00:00 |  |
| esportsbench | ok | 2026-12-14T19:45:27+00:00 | 2026-12-14T19:45:27+00:00 |  |
| leaguepedia | ok | 2026-12-14T20:05:32+00:00 | 2026-12-14T20:05:32+00:00 |  |
| leaguepedia_gcd | ok | 2026-12-14T19:46:41+00:00 | 2026-12-14T19:46:41+00:00 |  |
| lolesports | ok | 2026-12-14T19:46:35+00:00 | 2026-12-14T19:46:35+00:00 |  |
| lolwiki | falhou | 2026-11-16T04:02:31+00:00 |  | Module:ChampionData/data: api.php: HTTP 403 (<html lang="en"> <head> <title>Request blocked</title> <meta name="viewport" content="width=dev… |
| meraki | ok | 2026-12-14T19:45:23+00:00 | 2026-12-14T19:45:23+00:00 |  |
| oddspapi | parcial (com erros) | 2026-12-14T19:46:10+00:00 | 2026-12-14T19:46:10+00:00 | /historical-odds od184001743462182: 404 Client Error: Not Found for url: https://api.oddspapi.io/v4/historical-odds?fixtureId=od184001743462… |
| oracles_elixir | adiado (limite temporário da fonte) | 2026-12-14T19:45:37+00:00 | 2026-12-14T01:21:51+00:00 | 2026: cota de download do Google Drive excedida; mantida a cópia baixada em 2026-12-14 01:21 UTC, nova tentativa na próxima coleta |
| pandascore | ok | 2026-12-14T19:55:15+00:00 | 2026-12-14T19:55:15+00:00 |  |
| pandaskill | ok | 2026-12-14T19:45:44+00:00 | 2026-12-14T19:45:44+00:00 |  |
| riot_gcd | ok | 2026-12-14T19:45:24+00:00 | 2026-12-14T19:45:24+00:00 |  |

## Tabelas

| View no DuckDB | Fonte/tabela | Linhas | Colunas | Partições | Período | Tamanho | Atualizada em |
|---|---|---:|---:|---|---|---:|---|
| `raw.dd_champions` | ddragon/champions | 47,416 | 35 | única | — | 0.2 MB | 2026-12-08T21:35 |
| `raw.dd_items` | ddragon/items | 108,615 | 26 | única | — | 0.3 MB | 2026-12-08T21:35 |
| `raw.ebench_matches` | esportsbench/matches | 163,653 | 6 | única | 2011-03-14 a 2026-09-30 | 1.9 MB | 2026-11-17T00:18 |
| `raw.lp_leagues` | leaguepedia/Leagues | 194 | 6 | única | — | 0.0 MB | 2026-11-16T04:18 |
| `raw.lp_matchschedule` | leaguepedia/MatchSchedule | 174,565 | 74 | 2011–2026 (16) | 2011-03-14 a 2026-12-21 | 9.5 MB | 2026-12-14T19:49 |
| `raw.lp_picksandbanss7` | leaguepedia/PicksAndBansS7 | 99,254 | 55 | 2011–2026 (16) | — | 7.3 MB | 2026-12-13T18:07 |
| `raw.lp_playerredirects` | leaguepedia/PlayerRedirects | 33,515 | 4 | única | — | 1.0 MB | 2026-12-14T19:48 |
| `raw.lp_players` | leaguepedia/Players | 20,902 | 16 | única | — | 0.7 MB | 2026-12-14T19:47 |
| `raw.lp_rosterchanges` | leaguepedia/RosterChanges | 281,313 | 24 | 2011–2026 (16) | 2011-01-01 a 2026-12-14 | 9.3 MB | 2026-12-14T20:05 |
| `raw.lp_scoreboardgames` | leaguepedia/ScoreboardGames | 139,070 | 70 | 2011–2026 (16) | 2011-06-18 a 2026-12-14 | 18.4 MB | 2026-12-14T19:50 |
| `raw.lp_scoreboardplayers` | leaguepedia/ScoreboardPlayers | 1,390,700 | 45 | 2011–2026 (16) | 2011-06-18 a 2026-12-14 | 93.0 MB | 2026-12-14T20:03 |
| `raw.lp_teamredirects` | leaguepedia/TeamRedirects | 5,839 | 4 | única | — | 0.1 MB | 2026-12-14T19:46 |
| `raw.lp_teams` | leaguepedia/Teams | 3,588 | 24 | única | — | 0.3 MB | 2026-12-14T19:46 |
| `raw.lp_tournamentplayers` | leaguepedia/TournamentPlayers | 454,117 | 12 | 2011–2026 (16) | — | 6.9 MB | 2026-12-14T19:54 |
| `raw.lp_tournamentresults` | leaguepedia/TournamentResults | 96,375 | 29 | 2011–2026 (16) | — | 4.4 MB | 2026-12-14T20:05 |
| `raw.lp_tournaments` | leaguepedia/Tournaments | 10,623 | 34 | única | — | 0.8 MB | 2026-12-14T19:46 |
| `raw.lpgcd_pages` | leaguepedia_gcd/pages | 33,313 | 5 | única | 2018-02-20 a 2026-12-13 | 0.1 MB | 2026-12-14T19:46 |
| `raw.lpgcd_snapshots` | leaguepedia_gcd/snapshots | 4,067,016 | 10 | 2018–2026 (9) | 2018-02-20 a 2026-12-13 | 3.9 MB | 2026-12-14T19:46 |
| `raw.les_leagues` | lolesports/leagues | 52 | 7 | única | — | 0.0 MB | 2026-12-04T04:37 |
| `raw.les_match_games` | lolesports/match_games | 28,100 | 10 | única | — | 0.4 MB | 2026-11-16T02:15 |
| `raw.les_schedule` | lolesports/schedule | 11,486 | 21 | única | 2024-01-13 a 2027-02-21 | 0.2 MB | 2026-12-07T23:18 |
| `raw.les_standings_matches` | lolesports/standings_matches | 33,929 | 19 | única | — | 0.4 MB | 2026-12-05T12:19 |
| `raw.les_standings_rankings` | lolesports/standings_rankings | 4,457 | 14 | única | — | 0.1 MB | 2026-11-16T04:02 |
| `raw.les_standings_raw` | lolesports/standings_raw | 514 | 3 | única | — | 0.7 MB | 2026-12-06T18:17 |
| `raw.les_team_players` | lolesports/team_players | 5,269 | 5 | única | — | 0.1 MB | 2026-12-14T19:46 |
| `raw.les_teams` | lolesports/teams | 1,587 | 7 | única | — | 0.1 MB | 2026-12-12T18:38 |
| `raw.les_tournaments` | lolesports/tournaments | 520 | 6 | única | 2011-06-18 a 2027-07-31 | 0.0 MB | 2026-12-04T04:38 |
| `raw.mk_champions` | meraki/champions | 171 | 152 | única | — | 0.7 MB | 2026-11-16T03:59 |
| `raw.mk_champions_history` | meraki/champions_history | 171 | 153 | única | 2026-11-16 a 2026-11-16 | 0.7 MB | 2026-11-16T03:59 |
| `raw.mk_items` | meraki/items | 320 | 42 | única | — | 0.1 MB | 2026-11-16T03:59 |
| `raw.mk_items_history` | meraki/items_history | 320 | 43 | única | 2026-11-16 a 2026-11-16 | 0.1 MB | 2026-11-16T03:59 |
| `raw.odds_calls` | oddspapi/calls | 272 | 5 | 2026-11–2026-12 (2) | — | 0.3 MB | 2026-12-14T19:46 |
| `raw.odds_fixtures` | oddspapi/fixtures | 51 | 14 | única | 2026-11-14 a 2026-12-13 | 0.0 MB | 2026-12-14T01:21 |
| `raw.odds_historical_odds_raw` | oddspapi/historical_odds_raw | 9 | 4 | única | 2026-11-16 a 2026-12-14 | 0.3 MB | 2026-12-14T01:22 |
| `raw.oe_matches` | oracles_elixir/matches | 1,238,232 | 165 | 2014–2026 (13) | 2014-01-14 a 2026-12-06 | 205.5 MB | 2026-12-12T02:52 |
| `raw.ps_leagues` | pandascore/leagues | 137 | 5 | única | — | 0.1 MB | 2026-12-14T01:21 |
| `raw.ps_matches_past` | pandascore/matches_past | 48,047 | 26 | única | 2014-06-01 a 2026-12-13 | 12.3 MB | 2026-12-14T01:31 |
| `raw.ps_matches_upcoming` | pandascore/matches_upcoming | 45 | 26 | única | 2027-01-15 a 2027-02-21 | 0.0 MB | 2026-12-13T18:05 |
| `raw.ps_players` | pandascore/players | 9,924 | 11 | única | — | 0.8 MB | 2026-12-14T01:31 |
| `raw.ps_series` | pandascore/series | 873 | 11 | única | — | 0.2 MB | 2026-12-14T01:22 |
| `raw.ps_state` | pandascore/state | 1 | 2 | única | — | 0.0 MB | 2026-11-16T23:01 |
| `raw.ps_team_players` | pandascore/team_players | 2,574 | 4 | única | — | 0.0 MB | 2026-12-14T01:25 |
| `raw.ps_teams` | pandascore/teams | 1,955 | 7 | única | — | 0.3 MB | 2026-12-14T19:48 |
| `raw.ps_tournaments` | pandascore/tournaments | 2,212 | 16 | única | — | 7.9 MB | 2026-12-14T19:47 |
| `raw.pskill_game_events` | pandaskill/game_events | 1,884,740 | 8 | única | — | 14.5 MB | 2026-11-17T00:18 |
| `raw.pskill_game_metadata` | pandaskill/game_metadata | 37,459 | 9 | única | 2019-09-15 a 2024-09-14 | 0.6 MB | 2026-11-17T00:17 |
| `raw.pskill_game_players_stats` | pandaskill/game_players_stats | 374,554 | 28 | única | — | 9.3 MB | 2026-11-17T00:18 |
| `raw.pskill_pscores` | pandaskill/pscores | 373,880 | 3 | única | — | 2.1 MB | 2026-11-17T00:18 |
| `raw.pskill_skill_ratings` | pandaskill/skill_ratings | 373,880 | 20 | única | — | 37.3 MB | 2026-11-17T00:18 |
| `raw.gcd_contracts` | riot_gcd/contracts | 817 | 13 | única | — | 0.0 MB | 2026-12-14T19:45 |
| `raw.gcd_contracts_history` | riot_gcd/contracts_history | 3,915 | 14 | única | 2026-11-17 a 2026-12-14 | 0.1 MB | 2026-12-14T19:45 |
| `raw.gcd_sheets` | riot_gcd/sheets | 5 | 3 | única | — | 0.0 MB | 2026-12-14T19:45 |

**Total:** 11,570,546 linhas, 453.5 MB em Parquet.
