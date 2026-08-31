Complete, worked PotScript programs. See the [Standard Library](Standard-Library) page for
the builtins used here.

## Ore-sorting timer with a heartbeat over wifi

```
sethost("timer")

fn hms(ticks) {
    let secs = floor(ticks / 20)
    return str(floor(secs / 60)) + "m" + str(secs % 60) + "s"
}

let sorter = getBlock("up")
let pulses = num(load("pulses") or "0")
while true {
    sorter.rs_set(15)
    sleep(4)
    sorter.rs_set(0)
    pulses = pulses + 1
    store("pulses", pulses)
    broadcast(["pulse", pulses, hms(uptime())])
    sleep(196)      # 10s total cycle
}
```

## Monitor that collects heartbeats

```
sethost("monitor")
let counts = []
let names = []

while true {
    let msg = recv(600)             # 30s timeout
    if msg == nil {
        print("[quiet] " + str(len(names)) + " known hosts")
        continue
    }
    let from = msg[0]
    let at = find(names, from)
    if at < 0 {
        push(names, from)
        push(counts, 1)
        print("new host: " + from)
    } else {
        counts[at] = counts[at] + 1
    }
    print(from + " -> " + str(msg[1]))
}
```

## Interactive console app

```
print("pot shell. commands: light, pos, who, set <key> <value>, get <key>, quit")
while true {
    print("? ")
    let line = trim(read())
    let parts = split(line, " ")
    let cmd = lower(parts[0])

    if cmd == "quit" {
        print("bye")
        break
    } else if cmd == "light" {
        print("light: " + str(light()) + "  weather: " + weather())
    } else if cmd == "pos" {
        print(join(pos(), ", "))
    } else if cmd == "who" {
        let here = players(32)
        if len(here) == 0 { print("nobody nearby") } else { print(join(here, ", ")) }
    } else if cmd == "set" and len(parts) > 2 {
        remove(parts, 0)                 # drop "set"
        let key = remove(parts, 0)       # take the key, the rest is the value
        store(key, join(parts, " "))
        print("stored " + key)
    } else if cmd == "get" and len(parts) > 1 {
        print(load(parts[1]) or "(unset)")
    } else {
        print("unknown command")
    }
}
```

## Redstone-triggered alarm

```
sethost("alarm")
let tripwire = getBlock("down")
let siren = getBlock("up")
let armed = true
while true {
    if armed and tripwire.rs_get() > 0 {
        say("intruder detected!", 32)
        for i in range(6) {
            beep(24)
            siren.rs_set(15)
            sleep(5)
            siren.rs_set(0)
            beep(0)
            sleep(5)
        }
        broadcast(["alarm", pos()])
        sleep(100)
    }
    sleep(2)
}
```

## Mob alarm

Watches for hostile mobs, shows the nearest one on a sign, and fires a redstone pulse (e.g.
into a lamp or dispenser). Place a sign on the pot's north side and wire the top side to a
lamp.

```
let hostiles = ["minecraft:zombie", "minecraft:skeleton", "minecraft:creeper",
                "minecraft:spider", "minecraft:witch", "minecraft:enderman"]

let sign = getBlock("north")
let lamp = getBlock("up")
sign.write(["mob alarm", "all clear"], "lime")

while true {
    let found = nil
    for entry in entities(12) {
        # each entry is [type, name, distance], nearest first
        if contains(hostiles, entry[0]) {
            found = entry
            break
        }
    }

    if found != nil {
        sign.write(["! ALARM !", found[1], str(found[2]) + " blocks"], "red")
        lamp.rs_pulse(15, 10)
        beep(20)
    } else {
        sign.write(["mob alarm", "all clear"], "lime")
    }
    sleep(20)
}
```

## Doorbell that plays a tune

Wire a button to any side. `rs_wait` sleeps until the signal changes, so the pot does no
work at all between visitors.

```
let melody = [12, 16, 19, 24, 19, 24]

while true {
    let change = rs_wait()
    if change[1] > 0 {
        for note in melody {
            tone("bell", note)
            sleep(3)
        }
        say("someone is at the door", 24)
    }
}
```

## Talking vendor with a hologram

A pot that advertises itself, listens to nearby chat, and hands out redstone when asked.
Speak "open" near it to fire the output; ask "who" and it introduces itself.

```
sethost("vendor")
let vault = getBlock("down")
display("say 'open' to open the vault\nsay 'who' for info")

while true {
    let msg = hear()
    let text = lower(msg[1])
    if contains(text, "open") {
        say("opening for " + msg[0])
        tone("pling", 19)
        vault.rs_pulse(15, 60)
    } else if contains(text, "who") {
        say("I am " + hostname() + ", " + str(len(peers())) + " pots online")
    }
}
```

## Sign clock

Keeps a sign updated with the in-game day and time, plus the real-world time. Place a sign on
the pot's north side.

```
let sign = getBlock("north")

fn pad(n) {
    if n < 10 { return "0" + str(n) }
    return str(n)
}

while true {
    # in-game clock: 0 ticks = 06:00, 24000 ticks per day
    let t = daytime() % 24000
    let hour = floor(t / 1000 + 6) % 24
    let minute = floor((t % 1000) * 60 / 1000)

    # real-world clock (UTC), from unix seconds
    let now = realtime()
    let rh = floor(now / 3600) % 24
    let rm = floor(now / 60) % 60

    sign.write([
        "day " + str(day()),
        pad(hour) + ":" + pad(minute),
        "real (UTC)",
        pad(rh) + ":" + pad(rm)
    ], "cyan")
    sleep(20)
}
```

---

**See also:** [Errors & Gotchas](Errors-and-Gotchas) · [Wiki Home](Home)
