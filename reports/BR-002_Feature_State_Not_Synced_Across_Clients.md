# BR-002 – Feature state not synchronized across clients

## Environment
- Platform: Windows
- Application Type: Client–Server system
- Mode: Online / Multiplayer

## Preconditions
- User connected to an online session
- Feature X available in client settings

## Steps to Reproduce
1. Join an online session
2. Enable Feature X from client settings
3. Perform an action dependent on Feature X
4. Observe behavior from another connected client or server response

## Expected Result
Feature state is consistent and synchronized across all clients.

## Actual Result
Feature state applies only locally and is not synchronized with other clients.

## Severity
Major (S2)

## Priority
Medium–High

## Notes
- Causes inconsistent behavior between players
- Indicates client–server synchronization issue
