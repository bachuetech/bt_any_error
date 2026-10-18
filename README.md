# Project Title
BT Any Error

## Description
An easy-to-use, lightweight, zero-dependency generic Error that can be passed to another thread.

## Usage
```
use bt_any_error::any_error::{AnyErr, IntoAnyError};
    let legacy_result: Result<(), Box<dyn Error>> = Err(Box::new(LocalError(Rc::new("Danger!".to_string()))));
    let converted: Result<(), AnyErr> = legacy_result.any();
```

## Version History
* 0.1.0
    * Initial Release
* 0.1.1
    * Added type AnyRes<T> = Result<T, AnyErr>

## License
GPL-3.0-only