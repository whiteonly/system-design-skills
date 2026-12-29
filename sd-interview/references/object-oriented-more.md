# Object-oriented design: more problems

One problem so far: a vending machine. The method, scoring and seven other problems are in `object-oriented-design.md`. This design was written from general knowledge, not from the videos that the source lists offer. The Python (3.9+) was run with the tests described below.

## Design a vending machine

**The hard part.** Money and goods must agree at every moment, including when the machine cannot give change or the product gets stuck. The classes are easy; the order of operations is the test.

**Requirements.** Slots with a product, a price and a count; accept coins; choose a slot; deliver the product and the change; cancel and get the money back; staff refill and empty it. Ask: cards as well as cash? May a customer buy twice from one balance? What happens if there is no change: refuse, or keep the difference? Here: cash, one purchase, refuse.

**Core choices.**

- Money is integer cents, and the cash box is a *count per coin*, not a total. A machine with 10.00 in 2.00 coins cannot return 0.50.
- Two states carry the rules: `IDLE` (no money inside) and `HAS_MONEY`. Two states with three events need one `if`, not a class per state. Move to the State pattern when a third or fourth state brings its own behaviour (card authorisation pending, maintenance).
- The hardware sits behind an interface, `dispense(slot) -> bool`, so tests can make it jam.

| State | insert | select | cancel |
|---|---|---|---|
| `IDLE` | accept, go to `HAS_MONEY` | error: no money | nothing to return |
| `HAS_MONEY` | accept | deliver, change, go to `IDLE`; or error and stay | return coins, go to `IDLE` |

```python
from collections import Counter
from dataclasses import dataclass
from enum import Enum

class State(Enum):
    IDLE = "idle"
    HAS_MONEY = "has money"

class VendingError(Exception):
    pass

@dataclass
class Slot:
    product: str
    price: int                      # cents
    count: int

def make_change(amount, available):
    """Fewest coins that sum to amount, within the counts available; None if impossible."""
    best = {0: Counter()}           # sum -> smallest set of coins that reaches it
    for coin, count in available.items():
        step = dict(best)
        for total, used in best.items():
            for n in range(1, min(count, (amount - total) // coin) + 1):
                reached = total + n * coin
                size = sum(used.values()) + n
                if reached not in step or size < sum(step[reached].values()):
                    step[reached] = used + Counter({coin: n})
        best = step
    return best.get(amount)

class VendingMachine:
    COINS = (5, 10, 20, 50, 100, 200)

    def __init__(self, slots, cash, dispense):
        self._slots = slots                     # code -> Slot
        self._cash = Counter(cash)              # the machine's own coins
        self._inserted = Counter()              # still the customer's coins
        self._dispense = dispense               # dispense(code) -> bool, the motor

    @property
    def balance(self):
        return sum(coin * n for coin, n in self._inserted.items())

    @property
    def state(self):
        return State.HAS_MONEY if self._inserted else State.IDLE

    def insert(self, coin):
        if coin not in self.COINS:
            raise VendingError("coin not accepted")
        self._inserted[coin] += 1

    def cancel(self):
        coins, self._inserted = self._inserted, Counter()
        return coins                            # the same coins, so this can never fail

    def select(self, code):
        """Returns (product, change). On any error the customer's money stays untouched."""
        if self.state is State.IDLE:
            raise VendingError("insert money first")
        slot = self._slots.get(code)
        if slot is None or slot.count == 0:
            raise VendingError("not available")
        if self.balance < slot.price:
            raise VendingError(f"{slot.price - self.balance} missing")
        pool = self._cash + self._inserted      # the inserted coins may serve as change
        change = make_change(self.balance - slot.price, pool)
        if change is None:
            raise VendingError("exact amount only")
        if not self._dispense(code):            # everything else was checked before this
            raise VendingError("product stuck, choose another or cancel")
        slot.count -= 1
        self._cash = pool - change
        self._inserted = Counter()
        return slot.product, change

    def refill(self, code, amount):
        if amount < 1:
            raise ValueError("amount must be positive")
        self._slots[code].count += amount
```

**Why not greedy change?** Taking the largest coin first fails when coins run out. Return 60 from one 50 and three 20s: greedy takes the 50 and is stuck at 10, though 20 + 20 + 20 is right. The function above keeps the best set for each reachable sum. Amounts are small (a few hundred steps of 5 cents), so this costs nothing noticeable.

**Order of operations.** Check stock, money and *change* first, then move the motor, then book. Three orders that go wrong:

| Order | What happens |
|---|---|
| Take the money, then find no change | The customer is owed coins that the machine does not have |
| Lower the count, then dispense, and it jams | Stock is wrong, or the customer paid for nothing |
| Return coins from the common box on cancel | Can fail; hand back the inserted coins instead |

A power cut between the motor and the booking remains. A real machine writes "dispensing slot B2, balance 200" to durable memory first, reads the drop sensor, and settles the entry at restart.

**Tests worth writing.** Exact amount; change from the customer's own coins; no change possible; sold out; jam and then cancel; and an invariant over random sequences: *coins put in = coins given back + growth of the cash box + balance*, and products delivered = fall in stock.

**Concurrency.** One keypad means one customer. What does run in parallel is the coin sensor and the buttons, so send all events through one queue to one thread. Then no lock is needed, and "coin arrives during dispensing" is an ordinary event that waits.

**Follow-ups.** Cards: authorise the price, dispense, then capture; void on a jam; the state `AUTHORISING` now has a timeout, and the State pattern pays off (`commerce-and-money.md` for unknown outcomes). Several items on one balance: do not clear the balance after a sale. Promotions: a pricing strategy passed in, as in the parking lot. A fleet of 50,000 machines: each keeps selling offline, stores numbered sales events and uploads them later; the server removes duplicates by (machine, number) and plans refills.
