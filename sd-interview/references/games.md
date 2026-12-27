# Games

Designs: online chess (turn-based), a chess engine, a multiplayer card game, a real-time strategy or action game, a leaderboard. Choose the network model from the genre first:

| Genre | Model | Tolerable delay |
|---|---|---|
| Turn-based (chess, cards) | Server validates and stores each move | Seconds |
| Asynchronous turns (days per move) | Plain HTTP plus push notifications | Hours |
| Real-time strategy, thousands of units | Lockstep: send commands, all simulate | 100-250 ms |
| Shooter, action | Authoritative server, client prediction | 20-80 ms |

## Design an online chess service

**Scope.** Matchmaking by rating, timed games, spectators, history, cheating control. Quality: moves arrive in under 100 ms in a region, clocks are fair, no game is lost.

**Estimates.** 10M daily players x 5 games / 2 players = 25M games a day. At 80 half-moves each: 2 billion moves a day, 23k/s, peak 70k/s. Concurrency: 25M games x 10 min / 1,440 min = 174k on average, about 500k at peak. State in memory: 500k x 2 KB = 1 GB. A finished game is about 200 B of moves plus a 300 B header: 12.5 GB a day.

**Data model.**

```
games(game_id PK, white_id, black_id, time_control, state, result, started_at)
moves(game_id, ply, uci, clock_ms, at)   PK (game_id, ply)
ratings(user_id, pool, rating, deviation, volatility)
live game (memory + log): position, side to move, both clocks, last_move_at
```

**API.** WebSocket: `move {game_id, ply, uci}` returns `moved {ply, clocks}` or `rejected {reason}`; `resign`, `offer_draw`; HTTP: `POST /v1/seeks`, `GET /v1/games/{id}`.

**High-level design.** Gateway holds sockets. Game servers own games, partitioned by `game_id`, one actor per game. Moves are appended to a log, then broadcast. Matchmaking, ratings, analysis and spectators are separate consumers.

**Deep dives.**

- *Authority and idempotency.* The server checks legality and turn. `ply` is the sequence number: a repeated move with a `ply` already played is acknowledged, not applied twice.
- *Clocks.* The server's monotonic clock decides. Compensate measured network lag within a cap, or players with bad connections lose on time, and an uncapped allowance invites cheating. One concrete rule: accept the client's move time if it is at most 500 ms before arrival, otherwise use arrival minus 500 ms ([course design](https://interviewready.io/learn/system-design-course/chess_design/requirements_of_a_chess_website)). Timeouts need a timer per game: a timer wheel, not a scan.
- *Matchmaking.* A pool per time control, sorted by rating; the acceptable gap widens as you wait (±25, then ±50, ±100). One owner per pool removes the race of matching one player twice. Region only matters for very fast games.
- *Moving a game between servers.* Game state lives in memory, so two owners are worse than none. If a new server loads a range while the old one has not yet let go, Black's move lands on the old one, White's reply on the new one, and a legal move is rejected. Consistent hashing alone does not prevent this. The [course design](https://interviewready.io/learn/system-design-course/chess_design/requirements_of_a_chess_website) avoids it with fixed ranges and a restart to rebalance; a smoother way is a lease per range with a rising epoch, where the move log refuses appends from an older epoch.
- *Keep sockets apart from logic.* If the gateway also holds business code, each deployment drops every connection and all players reconnect together. Let it only hold sockets and forward bytes; the service behind it knows who is connected where.
- *Reconnect.* The client sends its last `ply` and receives the rest. Pause nothing; the clock runs.
- *Spectators.* 100k viewers of a final: fan out over read-only nodes with a small delay, which also stops assistance. Send each gateway one message with its list of viewers and let it copy at the last step.
- *Cheating.* Compare moves with engine choices over many games, time per move, and window focus; act on evidence across games, with human review.

**Bottlenecks and failures.** If a game server dies, another replays the log (80 moves at most) and credits the lost seconds to the clocks. Watch: move round trip, games recovered, queue time by rating band. **Follow-ups.** Tournaments (a pairing burst when each round ends), correspondence games, puzzles, bots.

## Design a chess engine

**Scope.** Given a position and a time budget, return a strong move. **Estimates.** About 35 legal moves a position: 6 half-moves of plain search is 35^6 = 1.8 billion positions. With perfect move ordering, alpha-beta visits about 2 x 35^3 = 86,000. Ordering is therefore worth more than raw speed.

**Data model.** Board as 12 bitboards of 64 bits plus castling, en passant and counters. Transposition table: Zobrist hash to (depth, score, bound type, best move). **API.** UCI text protocol: `position`, `go movetime 1000`, `bestmove`.

**High-level design.** Move generator, evaluation, search, time manager, opening book and endgame tables.

```python
def search(pos, depth, alpha, beta):
    """Negamax with alpha-beta. evaluate() is from the side to move."""
    if depth == 0 or pos.is_over():
        return pos.evaluate()
    best = float("-inf")
    for move in pos.ordered_moves():          # captures and earlier best moves first
        pos.push(move)
        score = -search(pos, depth - 1, -beta, -alpha)
        pos.pop()
        best = max(best, score)
        alpha = max(alpha, score)
        if alpha >= beta:
            break                             # the opponent would avoid this line
    return best
```

**Deep dives.** *Iterative deepening*: search depth 1, 2, 3...; it always has an answer when time ends, and each pass orders the next. *Quiescence*: continue captures at the leaves, or the engine stops in the middle of an exchange and misjudges it. *Pruning*: null move and late-move reductions. *Evaluation*: material plus position, or a small neural network updated incrementally (NNUE). *Parallelism*: several threads share the transposition table and search slightly different trees.

**Bottlenecks.** Move generation and cache misses in the table. **Follow-ups.** Run engines as a service (a queue of analysis jobs with node limits), difficulty levels, tree search guided by a policy network. Video: [Chess Engine Building](https://www.youtube.com/watch?v=U4ogK0MIzqk).

## Design a multiplayer card game

Poker or a trading-card game. The new problem is *hidden information*.

**Scope.** Tables of 2-8 players, live or asynchronous turns, reconnect, matchmaking. **Estimates.** 500k concurrent players, 6 a table: 83k tables; one action every 5 s per table: 17k actions/s. State 5 KB a table: 415 MB. Small; correctness and trust dominate.

**Data model.** `tables(table_id, rules_version, state, turn, deadline)`, `actions(table_id, seq, player_id, type, payload)`, `hands` inside the server state only, `wallets` in a separate transactional service. **API.** `join`, `act {table_id, seq, action}`, `state {view for this player}`.

**High-level design.** One actor per table holds the state machine: check the action, append to the log, apply, and send each player *their own view*.

**Deep dives.**

- *Hide by not sending.* An opponent's cards must never reach the client, not even encrypted with a key that the client has. Redact on the server per player.
- *Shuffling.* Fisher-Yates with a cryptographic random generator. 52! is about 2^226 orders, so a 64-bit seed can produce only a tiny part of them. For trust, publish a hash of the seed before the hand and reveal it after.
- *Turns.* Each has a deadline; on timeout, fold or play a default; a disconnected player keeps a time bank.
- *Asynchronous play.* State is saved after every action; the next player gets a push; the client rebuilds the table from state plus the actions since the last visit, to animate what happened. Matchmaking may pair people who are not online together. See the case below.
- *Money.* Chips move through the wallet with an idempotency key per hand.
- *Collusion.* Look for pairs who meet too often and play softly.

**Bottlenecks and failures.** Server crash: replay the action log; if a hand cannot be recovered, cancel it and refund by rule. Deploys: drain tables, and pin each running hand to its rules version. **Follow-ups.** Tournaments (balance tables, raise blinds on a clock), spectators with delay, bots.

**Case: adding asynchronous play to a live game, Hero Mages (2012).** Players of this cross-platform tactics game asked for turns spread over days, because friends were seldom online together. The developer's [plan](https://web.archive.org/web/20180929181117/http://www.indieflashblog.com/how-to-create-an-asynchronous-multiplayer-game.html) (a plan, not a report on results) contains the decisions you will meet:

- *When to save.* Its model, Hero Academy, let a player try up to five actions, undo them, and submit the turn as one write. Hero Mages rolls dice, so undo would allow re-rolling. Rule: offer undo only until something random or hidden has been revealed. With no undo, write each confirmed action at once.
- *One game, two modes.* Per-action writes also let a match turn live: on opening a game, join its room if somebody is there, otherwise load the saved state. Turn timers need a live and an asynchronous value.
- *Interface.* A list of games with opponent, last move and whose turn it is; a forfeit after a deadline (24 hours in the model); after your turn, go to the next waiting game. A reader adds that the alert should open that game directly.
- *Do not show drafts.* Another reader's example is a card game that streamed cards laid down and taken back, which slowed turns and leaked the hand. Send confirmed actions only.

## Design a real-time game like WarCraft

**Scope.** Matches of 2-12 players, hundreds of units, 30-60 min, replays, ranked play. **Estimates.** 200k concurrent matches x 8 players = 1.6M connections. Sending the state of 1,000 units x 20 B x 10 a second = 200 KB/s a player; sending commands only: 5 commands/s x 8 players x 20 B = 800 B/s. That 250-fold difference is why this genre uses lockstep.

**Data model.** Match record, command log per turn (which is also the replay: 60 min x 3,600 s x 800 B = 2.9 MB before compression), player ratings. **API.** Lobby and matchmaking over HTTP; in-match binary messages over UDP with own acknowledgements.

**High-level design.** Matchmaker makes a match, a fleet manager allocates a relay or game-server process in the region that minimises the worst ping, players connect, results go to a queue for ratings and storage.

**Deep dives.**

- *Lockstep.* Time is cut into turns of about 100 ms. A command issued in turn N runs in turn N+2 on every machine. The relay sends each turn's full set. If one player's packet is late, all wait, or the relay continues with an empty command for that player.
- *Determinism.* All clients must compute identical results: fixed-point numbers, seeded random numbers, a fixed iteration order. Compare a checksum of the state every few seconds; a mismatch is a desync, which ends the match.
- *Cheating.* Each client holds the full state, so "map hacks" are possible. An authoritative server that sends only visible units prevents it and costs bandwidth and server CPU.
- *The alternative for action games.* The client predicts its own moves at once; the server simulates at 30-60 ticks/s, and sends snapshots as deltas; the client corrects itself by replaying unacknowledged inputs, and shows others about 100 ms in the past. Lag compensation rewinds the server state to what the shooter saw.
- *Transport.* TCP holds later packets when one is lost, and old positions are useless anyway. UDP with small redundancy (repeat the last few commands in each packet) hides a loss without a round trip.
- *Matchmaking.* Balance skill, ping and waiting time; widen limits over time; keep parties together.

**Bottlenecks and failures.** Process per match, so a crash ends one match only. Reconnect in lockstep means replaying the whole command log at high speed, so store snapshots. New-release peaks need warm servers in each region. Watch: turn delay p95, desyncs per 1,000 matches, abandon rate, wait time. **Follow-ups.** Spectating with delay, seasons and leaderboards (next section), persistent worlds (spatial partitions with hand-over between servers). Browser version: [Real-time multiplayer in HTML5](http://buildnewgames.com/real-time-multiplayer/).

## Design a leaderboard

**Scope.** Submit scores; show the top 10, my rank, and the players around me; daily, weekly and all-time boards; boards per region and among friends; past seasons. Quality: visible within a second or two; ranks near the top exact.

**Estimates.** From the [leaderboard article](https://systemdesign.one/leaderboard-system-design/) (2023): 50M score updates a day, about 600/s; reads five times that, 3,000/s; 70M players. Its raw size is 32 B x 70M = 2.2 GB. One Redis node carries this load. Games peak hard after a release or at a season's end, so test at 10-20 times the average.

> Source correction: 2.2 GB counts only ID and score. A sorted set also keeps a hash-table entry and a skip-list node per member, so plan for roughly 100 B or more each, 7 GB up (our estimate; measure with `MEMORY USAGE` on a sample).

**Data model.**

```
score_events(event_id PK, player_id, match_id, points, at)          -- truth, SQL or log
board:{game}:{scope}:{period}   sorted set  member = player_id, score    -- derived, rebuildable
player:{id}                     hash        name, avatar
```

**API.** Scores come from the *game server*, not the player's device: `POST /internal/scores {event_id, player_id, match_id, points}`. Reads: `GET /v1/boards/{id}/top?limit=10`, `/players/{id}`, `/around/{id}?n=5`.

**High-level design.** Game server -> durable event -> consumer updates the boards -> readers. Top 10 is the same for everyone: cache it for a second at the edge, or push changes over the platform in `live-interaction.md`.

| Need | Command | Cost |
|---|---|---|
| Add points | `ZINCRBY board 25 p42` | O(log n) |
| Top 10 | `ZRANGE board 0 9 REV WITHSCORES` | O(log n + 10) |
| My rank | `ZREVRANK board p42` (0-based: add 1) | O(log n) |
| Around me | rank r, then `ZRANGE board r-5 r+5 REV`, floor at 0 | O(log n + 11) |

**Deep dives.**

- *Is SQL enough?* Often. Keep one row per player and board with an index on `(board_id, score desc)`. Top 10 is instant. A rank is `1 + count(*) where score > mine`: cheap near the top, slow in the middle of millions of rows, because it walks the index. The article puts the comfortable limit near 100,000 concurrent players and quotes about 10 s for a rank over 10M rows, without giving a source. Above that, use the sorted set, and keep SQL as the truth.
- *Idempotency.* A redelivered event must not add points twice, and `ZINCRBY` cannot tell. Record `event_id` first and increment only if it was new, both in one Lua script, or write absolute totals from the database with `ZADD`.
- *Ties.* Redis orders equal scores by member name, which is arbitrary for players. For "first to reach it wins", pack time into the score: `points * 2^31 + (2^31 - 1 - seconds since season start)`. Scores are doubles, exact to 2^53, so 22 bits remain for points (about 4.1 million). `ZINCRBY` no longer fits; compute the new value in a script.
- *Periods.* One key per day, week and season; each event updates all of them. Expire day keys after archiving the final order. A new period starts with an empty key, so there is no reset job. `ZUNIONSTORE` can add seven days into a week, but it is slow on large sets: run it on a replica or do it incrementally.
- *Friends.* Do not keep a board per person. Read the friends' scores with `ZMSCORE` and sort 200 numbers in the app, or in the client. (The article intersects sets with `ZINTERSTORE`, which writes a temporary key and needs both keys on one cluster slot.)
- *When one node is not enough.* First split by board, which is natural. For one giant board there are two ways. *By score range*: the top lives on one shard; rank = members in all higher shards + rank inside mine; a player whose score crosses a border must be removed from one and added to the other; ranges need rebalancing as scores inflate. *By player hash*: writes are even; top 10 is ten from each shard, merged; rank is the sum of `ZCOUNT` over all shards.
- *Approximate rank.* Nobody checks whether they are 4,812,377th. Keep exact ranks for the top 100,000, and derive the rest from a histogram of scores: "top 12%".
- *Cheating.* The server computes scores from match results. Bound points per match, compare with telemetry, hold suspicious entries for review, and show banned players a board that only they see.
- *"You were overtaken" alerts.* Send only for friends or the top 100, or each update wakes thousands. Deduplicate with a key per (player, rival, day).

> Source corrections. (1) The article's rank query counts `score >= mine`, so tied players are all placed too low; use `>` and add 1. It calls one rank lookup quadratic; one is linear, and only ranking everybody that way is quadratic. (2) For DynamoDB it suggests an index partitioned by player ID and sorted by score. Each partition then holds one player and nothing is sorted. Use `board_id#shard` as the partition key with a few shards, score as the sort key, and merge the shards' answers. (3) It says small sorted sets keep "only hashes"; they use a compact list (listpack). (4) A Bloom filter for "notify once" silently drops some alerts by false positives; a key with an expiry does not.

**Bottlenecks and failures.** Redis lost: serve the cached top list, rebuild from events or totals (70M players at 100,000 `ZADD`/s takes 12 minutes, so keep a replica). A failover can lose the last writes: replay events from the last checkpoint. Season end: freeze the key, wait for late events, publish, then pay rewards from the frozen copy. **Follow-ups.** Team boards, several regions (one owner region per global board; regional boards stay local), percentile rewards, decay of old scores.
