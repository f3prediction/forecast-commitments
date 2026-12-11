# F3 Prediction: proof that our predictions are made before the game

Anyone can say "we called it" after a game. This page lets you check, yourself, that we made our call before the game started and never changed it.

## How it works, in plain words

1. **Before the game** we write our prediction down and lock it. Locking it turns it into a "fingerprint": a long string of letters and numbers that is unique to that exact prediction. Change one letter of the prediction and the fingerprint is completely different.
2. **We publish the fingerprint here, before tip-off.** It does not show which team we picked. GitHub stamps the time, and we cannot change that stamp.
3. **After the game** we publish the prediction itself.
4. **You check that the two match.** Put our prediction into any free fingerprint calculator. If it gives the same fingerprint we published before the game, the prediction is the one we made beforehand.

## Try it now (about one minute, nothing to install)

This is our real prediction for San Antonio Spurs at Memphis Grizzlies on 8 December 2026. We picked the Spurs.

**Step 1.** Copy this whole line, from the first `{` to the last `}`:

```
{"away_team":"San Antonio Spurs","committed_at":"2026-12-09T02:00:01.866Z","date":"2026-12-08","game_pk":"0022601230","home_team":"Memphis Grizzlies","inner_sha256":"a667bb27554b5ea175431d15b8832b953283c06786a0db47265984176bd24f0f","pick":"San Antonio Spurs","salt":"698d09408f5277f46310adb1ed3a988d403fa4f2e5a5fd0707a0bbbc0e700a62","sport":"nba","tipoff_utc":"2026-12-09T02:30:00.000Z"}
```

**Step 2.** Search the web for "SHA-256 calculator" and open any one of them. Paste the line in. It will show a fingerprint.

**Step 3.** Check that the fingerprint is exactly this:

```
e3cf73510338eb3a3c6bc8e10310406e61d440b7a885de5026075a683d731c5e
```

If yours is different, you probably copied an extra space or a blank line at the end. Copy the line again and retry.

**Step 4.** Open [our list of fingerprints for that day](commitments/2026-12-08/nba.jsonl). The same fingerprint is there. Click "History" on that page to see when it was added: half an hour before the game started.

That is the whole proof. The pick was locked before tip-off, and what we showed afterwards is the same pick.

## Check any recent game

1. Go to https://f3prediction.com/results and find the game.
2. Press **Prove it** beside it. Your own browser does the four steps above and tells you whether it matches.

Prefer to do it by hand? Our predictions for a day are published at
`https://storage.googleapis.com/f3prediction-public-results/results/DATE/nba/day.jsonl`
(put the date in place of DATE, like 2026-12-08). For each game, copy the part after `"revealed":`, from `{` to `}`, and follow steps 2 to 4 above. The fingerprints for that date are in the `commitments` folder on this page.

## What this does and does not prove

- It proves which team we picked, and that we picked it before the game.
- It does not prove the final score. Check that with the league.
- We publish every prediction, win or lose. Predictions made before 6 November 2026 can be checked on request.
- Predictions stay published for 30 days after the game. The fingerprints here stay for good.

## For the technically minded

```bash
D=2026-12-08; S=nba
curl -s "https://storage.googleapis.com/f3prediction-public-results/results/$D/$S/day.jsonl" \
  | jq -cjS 'select(.revealed) | .revealed, "\n"' \
  | while IFS= read -r line; do printf '%s' "$line" | sha256sum | cut -c1-64; done
curl -s "https://raw.githubusercontent.com/f3prediction/forecast-commitments/main/commitments/$D/$S.jsonl"
```

Every hash printed by the first command must appear in the second, with `committed_at` earlier than `tipoff_utc`.
