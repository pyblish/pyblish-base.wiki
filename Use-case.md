A use case is a list of steps, typically defining interactions between an ACTOR and a SYSTEM, to achieve a goal.

```bash
# Legend
#  HOST: Content creation application; e.g. Maya
#  ACTOR: User, player, you
#  SYSTEM: Publish, the application
```

**Use-case 1 - Typical use**

```bash
# Typical use, an artist performs work and
# publishes onto a publicly visible location.
1.1: ACTOR runs HOST
1.2: ACTOR creates instances
1.3: ACTOR selects instances
1.4: ACTOR runs SYSTEM
1.5: ACTOR initiates publish
1.6: SYSTEM performs validation
1.7: Validation passes
1.8: SYSTEM performs export
1.9: SYSTEM looks for previous versions
1.10: No previous version found
1.11: SYSTEM creates first version
```

**Use-case 2 - Animation**

```bash
# An artist publishes an animation. In this scenario,
# the artist has already performed work; an existing
# version of the instance has already been published.
2.1: ACTOR selects INSTANCES
2.2: ACTOR configure INSTANCES
2.3: ACTOR runs SYSTEM
2.4: ACTOR initiates publish
2.5: SYSTEM performs validation
2.6: Validation passes
2.7: SYSTEM performs export
2.8: SYSTEM looks for previous versions
2.9: Previous version found
2.10: SYSTEM increments previous version
```

**Use-case 3 - Failure**

```bash
# Validation fails
3.1: ACTOR selects INSTANCES
3.2: ACTOR runs SYSTEM
3.3: ACTOR initiates publish
3.4: SYSTEM performs validation
3.5: Validation fails
3.6: SYSTEM reports failure
3.7: SYSTEM offers to solve issues
3.8: ACTOR accepts
3.9: SYSTEM solves issues
3.10: SYSTEM performs validation
3.11: SYSTEM performs export
```