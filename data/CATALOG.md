# Catálogo de dados

Gerado automaticamente em 2026-12-11 19:59 UTC a partir de `data/manifest/`. Não edite à mão.

## Fontes

| Fonte | Status | Última tentativa | Último sucesso | Observação |
|---|---|---|---|---|
| ddragon | ok | 2026-12-11T19:54:45+00:00 | 2026-12-11T19:54:45+00:00 |  |
| esportsbench | ok | 2026-12-11T19:54:31+00:00 | 2026-12-11T19:54:31+00:00 |  |
| leaguepedia | ok | 2026-12-11T19:59:06+00:00 | 2026-12-11T19:59:06+00:00 |  |
| leaguepedia_gcd | ok | 2026-12-11T19:55:55+00:00 | 2026-12-11T19:55:55+00:00 |  |
| lolesports | ok | 2026-12-11T19:55:46+00:00 | 2026-12-11T19:55:46+00:00 |  |
| lolwiki | falhou | 2026-11-16T04:02:31+00:00 |  | Module:ChampionData/data: api.php: HTTP 403 (<html lang="en"> <head> <title>Request blocked</title> <meta name="viewport" content="width=dev… |
| meraki | ok | 2026-12-11T19:54:37+00:00 | 2026-12-11T19:54:37+00:00 |  |
| oddspapi | parcial (com erros) | 2026-12-11T19:55:09+00:00 | 2026-12-11T19:55:09+00:00 | /historical-odds od184001743462180: 404 Client Error: Not Found for url: https://api.oddspapi.io/v4/historical-odds?fixtureId=od184001743462… |
| oracles_elixir | adiado (limite temporário da fonte) | 2026-12-11T19:54:39+00:00 | 2026-12-11T02:54:42+00:00 | 2026: cota de download do Google Drive excedida; mantida a cópia baixada em 2026-12-11 02:54 UTC, nova tentativa na próxima coleta |
| pandascore | ok | 2026-12-11T19:54:56+00:00 | 2026-12-11T19:54:56+00:00 |  |
| pandaskill | ok | 2026-12-11T19:54:34+00:00 | 2026-12-11T19:54:34+00:00 |  |
| riot_gcd | ok | 2026-12-11T19:54:37+00:00 | 2026-12-11T19:54:37+00:00 |  |

## Tabelas

| View no DuckDB | Fonte/tabela | Linhas | Colunas | Partições | Período | Tamanho | Atualizada em |
|---|---|---:|---:|---|---|---:|---|
| `raw.dd_champions` | ddragon/champions | 47,416 | 35 | única | — | 0.2 MB | 2026-12-08T21:35 |
| `raw.dd_items` | ddragon/items | 108,615 | 26 | única | — | 0.3 MB | 2026-12-08T21:35 |
| `raw.ebench_matches` | esportsbench/matches | 163,653 | 6 | única | 2011-03-14 a 2026-09-30 | 1.9 MB | 2026-11-17T00:18 |
| `raw.lp_leagues` | leaguepedia/Leagues | 194 | 6 | única | — | 0.0 MB | 2026-11-16T04:18 |
| `raw.lp_matchschedule` | leaguepedia/MatchSchedule | 174,552 | 74 | 2011–2026 (16) | 2011-03-14 a 2026-12-21 | 9.5 MB | 2026-12-11T19:55 |
| `raw.lp_picksandbanss7` | leaguepedia/PicksAndBansS7 | 99,244 | 55 | 2011–2026 (16) | — | 7.3 MB | 2026-12-11T02:56 |
| `raw.lp_playerredirects` | leaguepedia/PlayerRedirects | 33,496 | 4 | única | — | 1.0 MB | 2026-12-07T23:21 |
| `raw.lp_players` | leaguepedia/Players | 20,897 | 16 | única | — | 0.7 MB | 2026-12-07T23:19 |
| `raw.lp_rosterchanges` | leaguepedia/RosterChanges | 281,245 | 24 | 2011–2026 (16) | 2011-01-01 a 2026-12-11 | 9.3 MB | 2026-12-11T19:58 |
| `raw.lp_scoreboardgames` | leaguepedia/ScoreboardGames | 139,015 | 70 | 2011–2026 (16) | 2011-06-18 a 2026-12-11 | 18.4 MB | 2026-12-11T19:55 |
| `raw.lp_scoreboardplayers` | leaguepedia/ScoreboardPlayers | 1,390,150 | 45 | 2011–2026 (16) | 2011-06-18 a 2026-12-11 | 93.0 MB | 2026-12-11T19:58 |
| `raw.lp_teamredirects` | leaguepedia/TeamRedirects | 5,836 | 4 | única | — | 0.1 MB | 2026-12-07T23:18 |
| `raw.lp_teams` | leaguepedia/Teams | 3,587 | 24 | única | — | 0.3 MB | 2026-12-07T23:18 |
| `raw.lp_tournamentplayers` | leaguepedia/TournamentPlayers | 453,914 | 12 | 2011–2026 (16) | — | 6.9 MB | 2026-12-11T19:58 |
| `raw.lp_tournamentresults` | leaguepedia/TournamentResults | 96,372 | 29 | 2011–2026 (16) | — | 4.4 MB | 2026-12-11T19:59 |
| `raw.lp_tournaments` | leaguepedia/Tournaments | 10,621 | 34 | única | — | 0.8 MB | 2026-12-11T19:55 |
| `raw.lpgcd_pages` | leaguepedia_gcd/pages | 33,298 | 5 | única | 2018-02-20 a 2026-12-10 | 0.1 MB | 2026-12-11T19:55 |
| `raw.lpgcd_snapshots` | leaguepedia_gcd/snapshots | 4,064,571 | 10 | 2018–2026 (9) | 2018-02-20 a 2026-12-10 | 3.9 MB | 2026-12-11T19:55 |
| `raw.les_leagues` | lolesports/leagues | 52 | 7 | única | — | 0.0 MB | 2026-12-04T04:37 |
| `raw.les_match_games` | lolesports/match_games | 28,100 | 10 | única | — | 0.4 MB | 2026-11-16T02:15 |
| `raw.les_schedule` | lolesports/schedule | 11,486 | 21 | única | 2024-01-13 a 2027-02-21 | 0.2 MB | 2026-12-07T23:18 |
| `raw.les_standings_matches` | lolesports/standings_matches | 33,929 | 19 | única | — | 0.4 MB | 2026-12-05T12:19 |
| `raw.les_standings_rankings` | lolesports/standings_rankings | 4,457 | 14 | única | — | 0.1 MB | 2026-11-16T04:02 |
| `raw.les_standings_raw` | lolesports/standings_raw | 514 | 3 | única | — | 0.7 MB | 2026-12-06T18:17 |
| `raw.les_team_players` | lolesports/team_players | 5,300 | 5 | única | — | 0.1 MB | 2026-12-11T02:55 |
| `raw.les_teams` | lolesports/teams | 1,587 | 7 | única | — | 0.1 MB | 2026-12-07T23:18 |
| `raw.les_tournaments` | lolesports/tournaments | 520 | 6 | única | 2011-06-18 a 2027-07-31 | 0.0 MB | 2026-12-04T04:38 |
| `raw.mk_champions` | meraki/champions | 171 | 152 | única | — | 0.7 MB | 2026-11-16T03:59 |
| `raw.mk_champions_history` | meraki/champions_history | 171 | 153 | única | 2026-11-16 a 2026-11-16 | 0.7 MB | 2026-11-16T03:59 |
| `raw.mk_items` | meraki/items | 320 | 42 | única | — | 0.1 MB | 2026-11-16T03:59 |
| `raw.mk_items_history` | meraki/items_history | 320 | 43 | única | 2026-11-16 a 2026-11-16 | 0.1 MB | 2026-11-16T03:59 |
| `raw.odds_calls` | oddspapi/calls | 224 | 5 | 2026-11–2026-12 (2) | — | 0.3 MB | 2026-12-11T19:55 |
| `raw.odds_fixtures` | oddspapi/fixtures | 49 | 14 | única | 2026-11-14 a 2026-12-12 | 0.0 MB | 2026-12-11T19:54 |
| `raw.odds_historical_odds_raw` | oddspapi/historical_odds_raw | 7 | 4 | única | 2026-11-16 a 2026-12-06 | 0.3 MB | 2026-12-06T12:17 |
| `raw.oe_matches` | oracles_elixir/matches | 1,238,232 | 165 | 2014–2026 (13) | 2014-01-14 a 2026-12-06 | 205.5 MB | 2026-12-10T00:23 |
| `raw.ps_leagues` | pandascore/leagues | 136 | 5 | única | — | 0.1 MB | 2026-12-07T13:54 |
| `raw.ps_matches_past` | pandascore/matches_past | 48,045 | 26 | única | 2014-06-01 a 2026-12-08 | 12.3 MB | 2026-12-11T19:54 |
| `raw.ps_matches_upcoming` | pandascore/matches_upcoming | 42 | 26 | única | 2026-12-13 a 2027-02-08 | 0.0 MB | 2026-12-11T19:54 |
| `raw.ps_players` | pandascore/players | 9,918 | 11 | única | — | 0.8 MB | 2026-12-07T23:27 |
| `raw.ps_series` | pandascore/series | 872 | 11 | única | — | 0.2 MB | 2026-12-07T13:55 |
| `raw.ps_state` | pandascore/state | 1 | 2 | única | — | 0.0 MB | 2026-11-16T23:01 |
| `raw.ps_team_players` | pandascore/team_players | 2,579 | 4 | única | — | 0.0 MB | 2026-12-07T23:20 |
| `raw.ps_teams` | pandascore/teams | 1,952 | 7 | única | — | 0.3 MB | 2026-12-07T23:20 |
| `raw.ps_tournaments` | pandascore/tournaments | 2,211 | 16 | única | — | 7.9 MB | 2026-12-07T23:19 |
| `raw.pskill_game_events` | pandaskill/game_events | 1,884,740 | 8 | única | — | 14.5 MB | 2026-11-17T00:18 |
| `raw.pskill_game_metadata` | pandaskill/game_metadata | 37,459 | 9 | única | 2019-09-15 a 2024-09-14 | 0.6 MB | 2026-11-17T00:17 |
| `raw.pskill_game_players_stats` | pandaskill/game_players_stats | 374,554 | 28 | única | — | 9.3 MB | 2026-11-17T00:18 |
| `raw.pskill_pscores` | pandaskill/pscores | 373,880 | 3 | única | — | 2.1 MB | 2026-11-17T00:18 |
| `raw.pskill_skill_ratings` | pandaskill/skill_ratings | 373,880 | 20 | única | — | 37.3 MB | 2026-11-17T00:18 |
| `raw.gcd_contracts` | riot_gcd/contracts | 809 | 13 | única | — | 0.0 MB | 2026-12-09T17:04 |
| `raw.gcd_contracts_history` | riot_gcd/contracts_history | 3,543 | 14 | única | 2026-11-17 a 2026-12-09 | 0.1 MB | 2026-12-09T17:04 |
| `raw.gcd_sheets` | riot_gcd/sheets | 5 | 3 | única | — | 0.0 MB | 2026-12-09T17:04 |

**Total:** 11,566,741 linhas, 453.4 MB em Parquet.
