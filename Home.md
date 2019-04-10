Ported version for CakePHP and release app from

- Spryker StateMachine module: https://github.com/spryker/state-machine


## Key Differences 
Between the core (original) and this port.

- Rename: StateMachineItemStateLogs model instead of StateMachineItemStateHistory
- The Transfers have been removed in favor of the Entities for the Tables (1:1)

## Improvements
These might want to be ported back into the Spryker core one.

- More strictness (typehinting).

## Bugfixes
Should be ported back for sure.

- ...



## Tips

Update annotations inside the plugin from project via
```
bin/cake annotations all -v -p StateMachine
```
Use `-d` to dry-run first :)

We can create custom DTOs to have a more type-safe way of transferring data (instead of entities):
- Use [Dto](https://github.com/dereuromark/cakephp-dto) generated DTOs for more strictness.

Update DTOs from project via
```
bin/cake dto generate -v -p StateMachine
```