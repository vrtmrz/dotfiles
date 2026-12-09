<!-- @targets: codex -->
# Defect handling and regression verification

- Establish expected behaviour from the current specification and agreed scope before declaring a defect; intentional rejection or an unmet dependency is not by itself a defect. Before changing production code for a defect, add the smallest practical automated regression test. Run it against the unmodified implementation and confirm failure for the expected behaviour; dependency, fixture, permission, and environment failures are setup problems.
- Fix only after reproducing the defect, then rerun that test and broader checks proportionate to risk and scope.
- If automated reproduction is genuinely impractical, document why and define repeatable manual reproduction and verification before editing; report the coverage limitation.
- When changing an expectation, explain how the original fixture maps to the agreed behaviour and retain coverage of that scenario with behavioural assertions.
- A passing rerun alone proves no fix. Record the initial failure, rerun revision and conditions, and remaining uncertainty; distinguish a demonstrated fix from an unreproduced failure.
