# Șablon UiPath pentru faza 3

Robotul din faza 2 (proiect Process, Cross-platform, VB, aceleași pachete), plus apelul la agent, garda și un agent schelet. Robotul face tot ce e determinist; pentru fiecare element trimite agentului faptele (`facts_json`), primește `explanation`, `reason_codes` și `outcome`, verifică răspunsul și abia apoi scrie.

- `Main.xaml`: citește `GET /context` și `GET /config`, ca în faza 2, apoi are un exemplu pentru un singur element: faptele ca `JObject`, `DecideItem`, `GuardDecision` și fallback-ul `MANUAL_REVIEW`. Exemplul rulează doar cu `runAgentExample` = True, după ce puneți în `agentProcess` și `agentFolder` procesul și folderul agentului; așa cum vine, șablonul se oprește după `/config`.
- `HubRequest.xaml`: neschimbat din faza 2 (README-ul `SablonFaza2`).
- `DecideItem.xaml`: pornește agentul publicat pentru un element și îi citește răspunsul.
- `GuardDecision.xaml`: garda, de completat pentru proiectul vostru.
- `agent/`: soluția `SablonAgent`, cu agentul schelet `DecideItem`.

## DecideItem.xaml

| Argument | Ce este |
|---|---|
| `in_ProcessName` | numele procesului agentului în Orchestrator, adică numele agentului: `DecideItem` |
| `in_FolderPath` | calea completă a folderului în care l-ați publicat, de exemplu `<emailul vostru>'s workspace/SablonAgent` |
| `in_FactsJson` | faptele elementului, ca text JSON (mai jos) |
| `in_TimeoutMs` | cât așteaptă răspunsul, în milisecunde (implicit 120000) |
| `out_Ok` | False când ambele încercări au eșuat; atunci ieșirile de mai jos sunt goale |
| `out_Outcome` | rezultatul propus de agent |
| `out_ReasonCodes` | codurile propuse, ca `JArray` de texte |
| `out_Explanation` | explicația agentului, regulă cu regulă (pentru log și pentru apărare) |
| `out_RawOutput` | răspunsul brut al ultimei încercări (`OutputArguments` al jobului), gol dacă jobul a eșuat |

Pornește agentul cu Run Job (`ExecutionMode` Busy, `FailWhenFaulted` True) într-un Try Catch și verifică doar forma răspunsului: `outcome` text negol, `reason_codes` listă de texte, `explanation` text. Un job eșuat (Faulted, de exemplu un răspuns care încalcă schema agentului, sau timeout) ori un răspuns fără forma cerută se reîncearcă o dată; fiecare problemă apare în log ca Warn. Un `in_ProcessName`, `in_FolderPath` sau `in_FactsJson` gol oprește robotul: e o greșeală de configurare, nu a elementului.

Faptele se construiesc o dată, ca `JObject` (exemplul din `Main.xaml`), și se trimit compact:

```vb
factsJson = facts.ToString(Formatting.None).Replace("<", "\u003c").Replace(">", "\u003e")
```

Agentul primește faptele între `<facts>` și `</facts>`; cu `<` și `>` scrise așa, niciun text din fapte nu poate închide blocul (`DecideItem` face și el înlocuirea). În fapte: doar valori (date ISO, sume ca text zecimal, diferențele deja calculate, datele de bază), niciun verdict al regulilor.

## GuardDecision.xaml

| Argument | Ce este |
|---|---|
| `in_Outcome` | `out_Outcome` din `DecideItem` |
| `in_ReasonCodes` | `out_ReasonCodes` din `DecideItem` |
| `out_Accepted` | True când decizia poate fi scrisă |
| `out_Problem` | prima problemă găsită; gol când decizia e acceptată |

Așa cum vine, acceptă orice `outcome` negol. Adăugați verificările din adnotarea lui, în ordine: `outcome` din lista din SPEC; fiecare cod din lista din SPEC; fără duplicate; precedența și regulile sărite; codurile potrivite cu `outcome`; condițiile scrierilor (cu argumentele de care aveți nevoie, de exemplu faptele). Garda doar respinge un răspuns invalid; nu decide în locul agentului. Când `out_Ok` sau `out_Accepted` este False, robotul scrie `MANUAL_REVIEW` și notează motivul în log; exemplul nu pune coduri, verificați în SPEC ce cere un `MANUAL_REVIEW`.

## Agentul

`agent/` este o soluție Studio Web cu un agent autonom, fără unelte: intrare `facts_json` (text); ieșire `explanation` (text), `reason_codes` (listă de texte), `outcome` (text), în ordinea asta (modelul le scrie în ordine, iar explicația dinainte îl ajută să decidă); Temperature 1, Max tokens 4096, Max iterations 3. Promptul de sistem este un schelet în engleză: înlocuiți tot ce e între `[` și `]` cu regulile, codurile și precedența din SPEC.

1. **Creare:** din folderul șablonului, cu `uip login` făcut, `uip solution upload agent`. Sau în Studio Web, de mână: o soluție nouă cu un agent autonom, intrarea și ieșirile de mai sus în Data Manager, promptul de sistem și mesajul utilizatorului copiate din `agent/DecideItem/agent.json`. Upload-ul scrie în `agent/SablonAgent.uipx` id-ul dat de Studio Web, iar altă organizație refuză acel id: pentru ea puneți în `SolutionId` un GUID nou.
2. **Modelul:** în Properties, aliasul vostru; `claude-haiku-5-5-byo` din șablon ține doar locul lui. În `agent.json` puteți da și lista valorilor (`enum`) pentru `outcome` și coduri.
3. **Debug** în Studio Web, cu faptele unui element: gratuit.
4. **Publicare:** în Studio Web, Publish, apoi Deploy al pachetului într-un folder. Sau din folderul șablonului:

```bash
uip solution pack agent ./build --version 1.0.0
uip solution publish build/SablonAgent_1.0.0.zip --personal-workspace
uip solution deploy run -n SablonAgent --package-name SablonAgent --package-version 1.0.0 --personal-workspace --folder-name SablonAgent
```

`deploy run` afișează `FolderPath`, pentru `in_FolderPath`; procesul are numele agentului (`DecideItem`). O versiune nouă: `pack --version 1.0.1`, `publish`, apoi `uip solution deploy upgrade <deployment-key> --version 1.0.1`. Un folder din personal workspace îl vede doar proprietarul lui, deci robotul trebuie să ruleze în Studio-ul acestuia.

## Cost

Fiecare rulare a agentului publicat (un apel `DecideItem`, plus fiecare reîncercare) costă ~0,2% din creditele lunare ale organizației Community, oricare ar fi modelul. Debug-ul (Studio Web sau `uip agent debug`), robotul local și apelurile lui la hub nu costă credite. O rulare publică (~45 de elemente) înseamnă ~9% din lună: lucrați în debug, apoi rulați robotul cu agentul publicat întâi pe 1-2 scenarii (`--scenarios`). Un apel durează câteva secunde; tokenii îi plătiți furnizorului modelului.

## Rulare

Ca în faza 2, cu Studio logat în organizația agentului: Run Job pornește agentul cu identitatea robotului din Studio. Din Studio: `python bpa_runner.py --project A --suite public --manual`, puneți `BASE_URL` ca valoare implicită a lui `in_BaseUrl`, rulați `Main.xaml`, apoi apăsați Enter. Din linia de comandă, cu `uip login` în aceeași organizație:

```bash
python bpa_runner.py --project A --suite public -- uip rpa run --file-path Main.xaml --project-dir "CALEA_PROIECTULUI" --input-arguments "in_BaseUrl={base_url}"
```

Testul de repornire și `--stop-command`: README-ul `SablonFaza2`. La repornire refolosiți deciziile acceptate deja (de exemplu dintr-un fișier local), fără un nou apel la agent.
