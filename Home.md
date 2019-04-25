Ported version for CakePHP and release app from

- Spryker StateMachine module: https://github.com/spryker/state-machine


## Key Differences 
Between the core (original) and this port.

- The Transfers have been removed in favor of the Entities for the Tables (1:1)
- Command and Condition stacks are `string[]` and lazy-instantiated when needed.

## Improvements
These might want to be ported back into the Spryker core one.

- More strictness (typehinting) and PHPStan level 7.
- Test coverage

## Bugfixes
Should be ported back for sure.

- string vs int mixup on transfers https://github.com/spryker/spryker/pull/5243

## Already ported back
- https://github.com/spryker/spryker/pull/5232

## Ideas to think about
- Rename: StateMachineItemStateLogs model instead of StateMachineItemStateHistory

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