Ported version for CakePHP and release app from

- Spryker StateMachine module: https://github.com/spryker/state-machine


## Key Differences 
Between the core (original) and this port.

- Rename: StateMachineItemStateLogs model instead of StateMachineItemStateHistory
- Use [Dto](https://github.com/dereuromark/cakephp-dto) generated DTOs instead of Transfers for better strictness.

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

Update DTOs from project via
```
bin/cake dto generate -v -p StateMachine
```