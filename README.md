# tuwep

DNS wildcard coverage checker: tuwep takes a zone and a list of hostnames and says which ones are answered by a star record.

I wrote tuwep after a staging hostname that nobody had created kept resolving to production for a month. It is a small Ruby program.

## Extra reading

- USAGE.md for commands
- DESIGN.md for the matching algorithm

## Setup

```sh
gem build tuwep.gemspec && gem install ./tuwep-0.6.0.gem
```

Ruby 3.0 or later, with no runtime gems.

## Trying it

```sh
tuwep explain --zone corp.zone api.eu.corp.internal
```

Inside a Ruby script:

```ruby
zone = Starn::Zone.load("corp.zone")
hit = zone.answer("api.eu.corp.internal", :A)
puts hit.synthesised? ? hit.source : "explicit"
```

It exits 0 when each name is defined explicitly, 3 when any is synthesised, and 5 when the zone will not load.

## Switches

| Switch | Result |
|---|---|
| `--names hosts.txt` | check many names in one pass |
| `--type MX` | ask about a record type other than A |
| `--forbid '*.prod'` | fail if a star covers that subtree |
| `--trace` | show the closest encloser chosen at each step |

## Why the rules surprise people

A star matches any depth below its owner, not merely one level, so `*.corp.internal` answers for `a.b.c.corp.internal`. That stops as soon as some intermediate name exists, even one with no records of its own, because an empty node blocks synthesis beneath it.

## Situations reported

- A service record under `_tcp` creates the empty parents that switch off the star for that branch.
- An asterisk anywhere but the leftmost label is an ordinary character.
- A star delegation using NS records is undefined territory and is flagged.
- A name matched by the star but lacking the requested type returns an empty answer instead of an error.

## Questions

**Does it query live servers?**
No, only the zone text you supply.

**What about very large zones?**
Half a million records load in about four seconds.

**Are results repeatable?**
Names are reported in the order you gave them.

## Contributing

A trimmed zone of five lines that shows the wrong answer is ideal.

## Notes on synthesis

The server manufactures a record carrying the queried name, so logs on the client side give no hint that a star was involved. Signed zones prove the absence of a closer match alongside the answer. Certificate wildcards follow a different, single level rule, which is why a hostname can resolve and then fail its TLS handshake. Catch all records also hide typing mistakes in configuration.

## Example run

```
api.eu.corp.internal     star     *.corp.internal
db.corp.internal         explicit
x._tcp.corp.internal     nxdomain blocked by empty node
old.lab.corp.internal    star     *.lab.corp.internal
2 synthesised, 1 explicit, 1 missing
```

## Verification

Each scenario from the wildcard specification is stored as a tiny zone with its expected answers, and all 58 must agree before a release.

## Decisions

Explicit records always win and are never annotated as covered. Where standards leave behaviour open, tuwep says so and declines to pick. Everything is set through switches, keeping pipeline definitions self describing.

## Versions

- 0.6.0: added forbidding a subtree.
