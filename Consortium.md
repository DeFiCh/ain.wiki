### Enable Consortium

```
defi-cli setgov '{ "ATTRIBUTES": { "v0/params/feature/consortium": "true" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/consortium/<token_id>/mint_limit": "-1" }}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/consortium/<token_id>/mint_limit_daily": "-1" }}'
```

### Add Consortium Members

```
defi-cli setgov '{ "ATTRIBUTES": { "v0/consortium/<token_id>/members": {"01": {"name":"<member_name>", "ownerAddress":"<address>", "backingId":"<id>", "mintLimitDaily":10.00000000, "mintLimit":10.00000000 }}}'
defi-cli setgov '{ "ATTRIBUTES": { "v0/consortium/<token_id>/members": {"02": {"name":"<member_name>", "ownerAddress":"<address>", "backingId":"<id>", "mintLimitDaily":10.00000000, "mintLimit":10.00000000 }}}'
```

### Disable Consortium Member

```
defi-cli setgov '{ "ATTRIBUTES": { "v0/consortium/<token_id>/members": {"01": {"name":"<member_name>", "ownerAddress":"<address>", "backingId":"<id>", "mintLimitDaily":10.00000000, "mintLimit":10.00000000, "status":1 }}}'
```

### Consortium Burn Tokens

```
defi-cli burntokens '{"amounts":"<amount@token>","from":"<consortium_address>"}'
```

### Auth Preference

* Consortium, Foundation and token owner in wallet then token owner will mint.
* Consortium and Foundation in wallet then Foundation will mint.
* Consortium and token owner present then token owner will mint.
* Consortium for token can mint if not token owner.
* Token owner can mint if neither Foundation or Consortium is present.
* Token owner and Foundation in wallet then token owner will mint.
