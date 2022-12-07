# On-chain Governance

Summary: https://github.com/DeFiCh/pinkpaper/tree/main/governance

## Technical Summary: 

### Execution examples

```
defi-cli setgov '{ "ATTRIBUTES": { "v0/params/feature/gov": "true" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/params/feature/gov-payout": "true" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/gov/proposals/voting_period": "130000" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/gov/proposals/quorum": "1%" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/gov/proposals/fee_redistribution": "true" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/gov/proposals/fee_burn_pct": "50%" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/gov/proposals/cfp_fee": "1%" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/gov/proposals/cfp_required_votes": "50%" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/gov/proposals/voc_fee": "100.00000000" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/gov/proposals/voc_required_votes": "66.67%" }}'

```

### Global Feature flags

Default: false
Accepted: true/false

- v0/params/feature/gov
- v0/params/feature/gov-payout


#### v0/gov/proposals

- Period
  - Attribute: `v0/gov/proposals/voting_period`
  - Default: `130000` in blocks (~45 days)
  - Accepted: Any numeric value.

- 