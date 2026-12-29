# Object-oriented design

The round asks for classes, relations and working code for something that fits in one process. Seven worked problems with runnable Python 3.9+, then what to say about concurrency and scale.

Contents: [Method](#method-for-an-object-oriented-round) · [Parking lot](#design-a-parking-lot) · [Call centre](#design-a-call-center) · [Cards](#design-a-deck-of-cards) · [Hash map](#design-a-hash-map) · [LRU cache](#design-an-lru-cache) · [Chat server](#design-a-chat-server) · [Circular array](#design-a-circular-array) · [Corrections](#errors-to-avoid-from-the-source-solutions)

A vending machine, with exact change and a money invariant, is in [object-oriented-more.md](object-oriented-more.md).

## Method for an object-oriented round

1. **Clarify** (3-5 min). Who acts, what are the main use cases, what are the limits? One thread or many? Which rule is likely to change?
2. **Nouns to classes, verbs to methods.** Drop nouns that are only attributes. Give each fact one owner.
3. **Relations.** "Has a" by default; inheritance only if every subtype can stand in for its parent. Different *behaviour* justifies a subclass; different *data* is a field or an enum.
4. **Interfaces before bodies.** Write signatures and agree on them, then fill in the most interesting method.
5. **State machines** for anything with a life cycle (call, ticket, order): list the states and the legal moves.
6. **Walk through** one success and one failure. Then extend with the interviewer's change, which is the real test.

Patterns that come up: strategy (pricing, allocation), state, observer (events), factory (creating variants), composite (floors and spots). Name one only when it removes a conditional or isolates a change. Singletons are usually a mistake: pass the object in, so that tests can replace it.

**Scoring.** Clear ownership, small interfaces, legal states enforced, code that runs, a change absorbed in one place.

## Design a parking lot

**Requirements.** Several levels; motorcycle, compact and large spots; a motorcycle fits anywhere, a car in compact or large, a bus needs five adjacent large spots in a row; ticket at entry, fee at exit. **Core choice.** Fitting rules are data, so vehicles need no subclasses. Pricing is a strategy.

```python
import itertools
from dataclasses import dataclass, field
from enum import IntEnum

class Size(IntEnum):
    MOTORCYCLE = 0
    COMPACT = 1
    LARGE = 2

@dataclass(frozen=True)
class VehicleType:
    name: str
    min_size: Size
    spots: int = 1

MOTORCYCLE = VehicleType("motorcycle", Size.MOTORCYCLE)
CAR = VehicleType("car", Size.COMPACT)
BUS = VehicleType("bus", Size.LARGE, spots=5)

@dataclass
class Spot:
    level: int
    row: int
    number: int
    size: Size
    plate: str = None

@dataclass(frozen=True)
class Ticket:
    ticket_id: int
    plate: str
    kind: VehicleType
    entered_at: float
    spots: tuple = field(repr=False)

class LotFull(Exception):
    pass

def hourly(rates):
    """Pricing strategy: started hours x rate per vehicle type, in cents."""
    def price(ticket, now):
        hours = max(1, -(-int(now - ticket.entered_at) // 3600))
        return hours * rates[ticket.kind.name]
    return price

class ParkingLot:
    def __init__(self, spots, price):
        self._rows = {}
        for s in sorted(spots, key=lambda s: (s.level, s.row, s.number)):
            self._rows.setdefault((s.level, s.row), []).append(s)
        self._price, self._ids, self._active = price, itertools.count(1), {}

    def enter(self, plate, kind, now):
        if any(t.plate == plate for t in self._active.values()):
            raise ValueError("vehicle is already parked")
        spots = self._find(kind)
        if spots is None:
            raise LotFull(kind.name)
        for s in spots:
            s.plate = plate
        ticket = Ticket(next(self._ids), plate, kind, now, tuple(spots))
        self._active[ticket.ticket_id] = ticket
        return ticket

    def leave(self, ticket_id, now):
        ticket = self._active.pop(ticket_id)          # KeyError: unknown or already used
        for s in ticket.spots:
            s.plate = None
        return self._price(ticket, now)

    def _find(self, kind):
        # smallest suitable size first, so cars do not use up the large spots
        for size in (s for s in Size if s >= kind.min_size):
            for row in self._rows.values():
                run = []
                for spot in row:
                    adjacent = not run or spot.number == run[-1].number + 1
                    if spot.plate is None and spot.size == size:
                        run = run + [spot] if adjacent else [spot]
                        if len(run) == kind.spots:
                            return run
                    else:
                        run = []
        return None
```

**Discussion.** The search is O(spots). For big lots keep a free list (heap by distance) per size for single-spot vehicles and scan only for buses. **Concurrency.** Two gates may take one spot: one lock per level, or in a database a conditional update on the spot row. **Follow-ups.** Reservations, charging spots (an attribute set and not a new subclass for each kind), lost ticket, display counts (observer), several lots.

## Design a call center

**Requirements.** Three ranks: operator, supervisor, director. A call goes to the lowest free rank that may take it; it can be escalated; waiting calls are served when somebody is free. **Core choice.** Rank is data. The centre owns the queues; employees do not know the dispatch rules.

```python
from collections import deque
from enum import Enum, IntEnum

class Rank(IntEnum):
    OPERATOR = 0
    SUPERVISOR = 1
    DIRECTOR = 2

class CallState(Enum):
    WAITING = "waiting"
    ACTIVE = "active"
    DONE = "done"

class Call:
    def __init__(self, caller, rank=Rank.OPERATOR):
        self.caller, self.rank = caller, rank
        self.state, self.employee = CallState.WAITING, None

class Employee:
    def __init__(self, name, rank):
        self.name, self.rank, self.call = name, rank, None

class CallCenter:
    def __init__(self, employees):
        self._free = {r: deque(e for e in employees if e.rank == r) for r in Rank}
        self._waiting = {r: deque() for r in Rank}

    def dispatch(self, call):
        for rank in (r for r in Rank if r >= call.rank):
            if self._free[rank]:
                self._assign(self._free[rank].popleft(), call)
                return call.employee
        self._waiting[call.rank].append(call)
        return None

    def complete(self, call):
        employee = self._detach(call)
        call.state = CallState.DONE
        self._next_for(employee)

    def escalate(self, call):
        if call.rank == Rank.DIRECTOR or call.employee is None or call.employee.rank == Rank.DIRECTOR:
            raise ValueError("cannot escalate this call")
        employee = self._detach(call)
        call.rank = Rank(employee.rank + 1)           # above whoever held it
        self.dispatch(call)                           # place the caller first ...
        self._next_for(employee)                      # ... then reuse the employee
        return call.employee

    def _assign(self, employee, call):
        employee.call, call.employee, call.state = call, employee, CallState.ACTIVE

    def _detach(self, call):
        if call.state is not CallState.ACTIVE:
            raise ValueError("call is not active")
        employee = call.employee
        employee.call = call.employee = None
        call.state = CallState.WAITING
        return employee

    def _next_for(self, employee):
        # hardest waiting call this person may take: fewer people can handle it
        for rank in sorted((r for r in Rank if r <= employee.rank), reverse=True):
            if self._waiting[rank]:
                self._assign(employee, self._waiting[rank].popleft())
                return
        self._free[employee.rank].append(employee)
```

**Discussion.** Serving the hardest calls first can starve simple ones; add ageing if it does. **Concurrency.** One lock or a single event loop around the centre. **Follow-ups.** Skills and languages (match on sets), callbacks, waiting-time estimate: with 10 agents, 5-minute calls and 20 callers ahead, about 20 x 5 / 10 = 10 min. At scale: queues in a broker and agent state in a shared store.

## Design a deck of cards

**Requirements.** A generic deck for many games, plus blackjack. **Core choice.** A card is an immutable value and knows nothing of blackjack. Scores belong to the game.

```python
import random
from dataclasses import dataclass
from enum import Enum

class Suit(Enum):
    CLUBS = "C"
    DIAMONDS = "D"
    HEARTS = "H"
    SPADES = "S"

@dataclass(frozen=True)
class Card:
    rank: int                                   # 1 = ace ... 11, 12, 13 = jack, queen, king
    suit: Suit

    def __post_init__(self):
        if not 1 <= self.rank <= 13:
            raise ValueError(f"bad rank {self.rank}")

class Deck:
    def __init__(self, packs=1, rng=None):
        self._rng = rng or random.SystemRandom()
        self._cards = [Card(r, s) for _ in range(packs) for s in Suit for r in range(1, 14)]
        self._next = 0

    def shuffle(self):
        c = self._cards
        for i in range(len(c) - 1, 0, -1):      # Fisher-Yates: every order equally likely
            j = self._rng.randrange(i + 1)
            c[i], c[j] = c[j], c[i]
        self._next = 0

    def deal(self):
        if self._next == len(self._cards):
            raise IndexError("deck is empty")
        self._next += 1
        return self._cards[self._next - 1]

    def __len__(self):
        return len(self._cards) - self._next

class BlackjackHand:
    def __init__(self, cards=()):
        self.cards = list(cards)

    def score(self):
        """Best total: at most one ace can count as 11 without going over 21."""
        total = sum(min(c.rank, 10) for c in self.cards)
        soft = any(c.rank == 1 for c in self.cards) and total + 10 <= 21
        return total + 10 if soft else total

    def is_bust(self):
        return self.score() > 21

    def is_blackjack(self):
        return len(self.cards) == 2 and self.score() == 21
```

**Discussion.** Swapping each card with *any* position is biased: n^n paths cannot divide evenly over n! orders. Pass in the random source so tests are repeatable. **Follow-ups.** Splitting hands, several packs with a cut card, other games (a `Hand` protocol with `score`), and an online version (`games.md`).

## Design a hash map

**Requirements.** `put`, `get`, `remove` in O(1) on average, any hashable key, grows by itself. Choose separate chaining (simple, tolerant of high load) or open addressing (better for the CPU cache, needs tombstones).

```python
class HashMap:
    _MISSING = object()

    def __init__(self, capacity=8, max_load=0.75):
        self._buckets = [[] for _ in range(capacity)]
        self._size, self._max_load = 0, max_load

    def _bucket(self, key):
        return self._buckets[hash(key) % len(self._buckets)]

    def put(self, key, value):
        bucket = self._bucket(key)
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)
                return
        bucket.append((key, value))
        self._size += 1
        if self._size > self._max_load * len(self._buckets):
            self._resize(2 * len(self._buckets))

    def get(self, key, default=_MISSING):
        for k, v in self._bucket(key):
            if k == key:
                return v
        if default is self._MISSING:
            raise KeyError(key)
        return default

    def remove(self, key):
        bucket = self._bucket(key)
        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket[i] = bucket[-1]          # order in a bucket does not matter
                bucket.pop()
                self._size -= 1
                return v
        raise KeyError(key)

    def _resize(self, capacity):
        old, self._buckets = self._buckets, [[] for _ in range(capacity)]
        for bucket in old:
            for k, v in bucket:
                self._bucket(k).append((k, v))

    def __len__(self):
        return self._size
```

**Discussion.** Doubling makes the total copy cost less than 2n, so inserts are O(1) amortised; a single insert may be O(n). To avoid that pause, move a few buckets on each operation, as Redis does. Keys must not change while stored. Attackers can choose colliding keys: use a seeded hash. **Concurrency.** Lock striping per group of buckets; resize needs all stripes. **Follow-ups.** Ordered iteration, over many machines (consistent hashing, `infrastructure.md`).

## Design an LRU cache

**Requirements.** Fixed capacity; `get` and `put` O(1); evict the least recently used. A hash map finds the node and a doubly linked list keeps the order. Sentinel nodes remove the empty-list cases.

```python
import threading

class _Node:
    __slots__ = ("key", "value", "prev", "next")
    def __init__(self, key=None, value=None):
        self.key, self.value = key, value       # the key is needed to delete the map entry on eviction

class LRUCache:
    def __init__(self, capacity):
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self._capacity, self._map, self._lock = capacity, {}, threading.Lock()
        self._head, self._tail = _Node(), _Node()           # head side = most recent
        self._head.next, self._tail.prev = self._tail, self._head

    def get(self, key, default=None):
        with self._lock:
            node = self._map.get(key)
            if node is None:
                return default
            self._unlink(node)
            self._push_front(node)
            return node.value

    def put(self, key, value):
        with self._lock:
            node = self._map.get(key)
            if node is not None:
                node.value = value
                self._unlink(node)
            else:
                if len(self._map) == self._capacity:
                    oldest = self._tail.prev
                    self._unlink(oldest)
                    del self._map[oldest.key]
                node = self._map[key] = _Node(key, value)
            self._push_front(node)

    def _unlink(self, node):
        node.prev.next, node.next.prev = node.next, node.prev

    def _push_front(self, node):
        node.prev, node.next = self._head, self._head.next
        self._head.next.prev = node
        self._head.next = node

    def __len__(self):
        return len(self._map)
```

**Discussion.** In Python, `OrderedDict` with `move_to_end` does the same in ten lines; say so, then write the list if asked. `get` changes the order, so a read lock is not enough. Under contention, shard by key hash or record accesses in a buffer and apply them in batches. **Follow-ups.** TTL (check on read, plus sweep), LFU (a list per frequency), limit by bytes, scan resistance, distributed version (`infrastructure.md`).

## Design a chat server

**Requirements.** Users, friend requests, private and group chats, history, delivery to connected users. **Core choice.** A private chat is a conversation with two fixed members and needs no separate message logic. The service owns the rules; connections are observers.

```python
import itertools
from dataclasses import dataclass

@dataclass(frozen=True)
class Message:
    seq: int
    sender: str
    text: str
    at: float

class Conversation:
    def __init__(self, conv_id, members, is_group):
        self.conv_id, self.members, self.is_group = conv_id, set(members), is_group
        self.messages = []

    def post(self, sender, text, at):
        if sender not in self.members:
            raise PermissionError(f"{sender} is not a member")
        message = Message(len(self.messages) + 1, sender, text, at)
        self.messages.append(message)
        return message

class ChatService:
    def __init__(self):
        self._users, self._friends, self._requests = set(), set(), set()
        self._conversations, self._private, self._sinks = {}, {}, {}
        self._ids = itertools.count(1)

    def register(self, user):
        if user in self._users:
            raise ValueError("user exists")
        self._users.add(user)

    def connect(self, user, sink):              # sink(conv_id, message) is called on delivery
        self._sinks[user] = sink

    def disconnect(self, user):
        self._sinks.pop(user, None)

    def request_friend(self, sender, target):
        if sender == target or not {sender, target} <= self._users:
            raise ValueError("invalid request")
        if (target, sender) in self._requests:  # both asked: that is an agreement
            self.accept_friend(sender, target)
        elif frozenset((sender, target)) not in self._friends:
            self._requests.add((sender, target))

    def accept_friend(self, user, requester):
        self._requests.remove((requester, user))            # KeyError: there was no request
        self._friends.add(frozenset((user, requester)))

    def reject_friend(self, user, requester):
        self._requests.remove((requester, user))

    def private_chat(self, a, b):
        pair = frozenset((a, b))
        if pair not in self._friends:
            raise PermissionError("not friends")
        if pair not in self._private:
            self._private[pair] = self._create(pair, is_group=False)
        return self._private[pair]

    def group_chat(self, members):
        return self._create(members, is_group=True)

    def add_member(self, conv_id, by, user):
        conv = self._conversations[conv_id]
        if not conv.is_group or by not in conv.members or user not in self._users:
            raise PermissionError("cannot add this member")
        conv.members.add(user)

    def send(self, sender, conv_id, text, at):
        conv = self._conversations[conv_id]
        message = conv.post(sender, text, at)               # store first, then deliver
        for user in conv.members - {sender}:
            if user in self._sinks:
                self._sinks[user](conv_id, message)
        return message

    def history(self, user, conv_id, after_seq=0):
        conv = self._conversations[conv_id]
        if user not in conv.members:
            raise PermissionError("not a member")
        return conv.messages[after_seq:]

    def _create(self, members, is_group):
        conv = Conversation(next(self._ids), members, is_group)
        self._conversations[conv.conv_id] = conv
        return conv.conv_id
```

**Discussion.** A sequence per conversation lets a client that was away call `history(after_seq)`. Delivery runs inside `send`, so one slow connection blocks the sender: give each connection a bounded queue. Passwords belong to an authentication service, not to `User`. **Follow-ups.** Read receipts (last seq per member), blocking, history visible only from the time of joining. The distributed version is in `messaging-and-email.md`.

## Design a circular array

**Requirements.** Either a ring buffer (fixed queue) or an array that rotates in O(1); ask which. One structure serves both: a list plus a head offset, with index i at `(head + i) mod capacity`.

```python
class CircularArray:
    def __init__(self, capacity, overwrite=False):
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self._data = [None] * capacity
        self._head = self._size = 0
        self._overwrite = overwrite

    def _slot(self, i):
        if not 0 <= i < self._size:
            raise IndexError(i)
        return (self._head + i) % len(self._data)

    def append(self, item):
        if self._size == len(self._data):
            if not self._overwrite:
                raise OverflowError("buffer is full")
            self._data[self._head] = item                   # replace the oldest
            self._head = (self._head + 1) % len(self._data)
        else:
            self._data[(self._head + self._size) % len(self._data)] = item
            self._size += 1

    def popleft(self):
        slot = self._slot(0)
        item, self._data[slot] = self._data[slot], None     # drop the reference
        self._head = (self._head + 1) % len(self._data)
        self._size -= 1
        return item

    def rotate(self, k):
        """Make element k the first. O(1), only when full; otherwise the gap is in the way."""
        if self._size != len(self._data):
            raise ValueError("rotate needs a full array")
        self._head = (self._head + k) % len(self._data)

    def __getitem__(self, i):
        return self._data[self._slot(i)]

    def __setitem__(self, i, value):
        self._data[self._slot(i)] = value

    def __len__(self):
        return self._size

    def __iter__(self):
        return (self[i] for i in range(self._size))
```

**Discussion.** Storing the size avoids the classic doubt whether `head == tail` means empty or full. With a power-of-two capacity, `& (capacity - 1)` replaces the modulo. **Concurrency.** With one producer and one consumer it can work without locks: the producer writes only the tail and the consumer only the head, with release and acquire ordering, and the two counters on separate cache lines. **Follow-ups.** Growing (copy in logical order), blocking versions, use in logs, audio and rolling windows.

## Errors to avoid from the source solutions

The primer's notebooks are outlines ("under development") and contain bugs worth knowing, since interviewers like to ask "what is wrong here?":

| Problem | Bug | Effect |
|---|---|---|
| Call center | `Supervisor` and `Director` call `super(Operator, self)`; the constructor needs a `call_center` that nobody passes; escalation sets `call.level` while dispatch reads `call.rank` | Construction fails; escalated calls would go back to operators |
| Deck of cards | `sys.MAXSIZE` instead of `sys.maxsize`; the shuffle is empty | `AttributeError` on scoring |
| LRU cache | The node keeps no key and its constructor assigns the built-in `next`; `set(results, query)` has its arguments reversed | Eviction fails; callers mix up the arguments |
| Parking lot | `self.spot_size` is read, never assigned; a spot has `spot_size`, but vehicles check `spot.size`; free spots start at 0 | No vehicle can be created or placed |
| Chat | `PrivateChat` calls the parent without `chat_id` | `TypeError` |
| Hash table | Fixed size; `key % size` works for numbers only | Degrades to O(n); strings break |

More on principles and patterns in `sd-engineering-practice`; a pattern catalogue is at [SourceMaking](http://sourcemaking.com/design-patterns-and-tips).
