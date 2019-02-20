# Input sanitization

We sanitize inputs using field-specific whitelisting. Only whitelisted characters are allowed in front-end input boxes. The back end rejects posts whose fields contain characters off the whitelist.

## Field-specific whitelists
The following fields have the indicated whitelists applied:
1. Room Code: [A-Z]
1. Game Name: [-A-Za-z ,0-9]
1. Lib: [-A-Za-z ,0-9."']

## Front-end and back-end
Run the same sanitization function on the front and back end.

## Idempotency
Sanitization must be idempotent.

## References
1. [OWASP XSS prevention cheat sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.md)

## Ehancement
[Issue 116](https://github.com/douglasnaphas/madliberation/issues/116) is open to enhance XSS sanitization.