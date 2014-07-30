A use case is a list of steps defining interactions between an USER and a SYSTEM to achieve a goal.

```bash
# Legend
#  HOST: Content creation application; e.g. Maya
#  USER: You
#  SYSTEM: Publish, the application
```

**Use-case 1 - Typical use**

```bash
# Publishing onto a publicly visible location.
1.1: USER selects INSTANCES
1.2: USER runs SYSTEM
1.3: USER initiates publish
1.4: SYSTEM performs validation
1.5: Validation passes
1.6: SYSTEM performs export
1.7: SYSTEM looks for previous versions
1.8: No previous version found
1.9: SYSTEM creates first version
```

**Use-case 2 - Animation**

```bash
# An artist publishes an animation. In this scenario,
# the artist has already performed work; an existing
# version of the instance has already been published.
2.1: USER selects INSTANCES
2.2: USER configure INSTANCES
2.3: USER runs SYSTEM
2.4: USER initiates publish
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
3.1: USER selects INSTANCES
3.2: USER runs SYSTEM
3.3: USER initiates publish
3.4: SYSTEM performs validation
3.5: Validation fails
3.6: SYSTEM reports failure
3.7: SYSTEM offers to solve issues
3.8: USER accepts
3.9: SYSTEM attempts to solve issues
3.10: SYSTEM solves issues
3.11: SYSTEM performs validation
3.12: Validation passes
3.13: SYSTEM performs export
```