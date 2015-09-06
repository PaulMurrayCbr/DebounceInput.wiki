`DebouncedInput` wraps an input pin, providing an interface to detect debounced state and state changes on the pin.

`DebouncedInput` uses a [[`DebounceFilter`]] to perform the debouncing.

The constructor initialises the pin to `INPUT_PULLUP`, which is the usual case. If you don't want this, then you can set the pin mode in your setup(), or directly use [[DebounceFilter]].

The pin should be 'read' frequently - at the top of your `loop( )` where you usually read all of your inputs. The underlying code will sample the pin no more than once every 4ms.

The state change functions will indicate if the state changed as a result of the last read. This is done irrespective of whether or not the pin was actually sampled. This means that if you do two reads in sucession, by calling `read()` or by calling the convenience `readXX()` methods, then the second call will reset the state-chage bit.

So don't do that.

See the [[Examples]] for usage tips. 

# Constructor

**[`DebounceInput(int pin)`](id:DebounceInput)**

Use `pin` as a source of input samples. Performs a `pinMode(pin, INPUT_PULLUP)` on the pin.


# Methods

**[`boolean read()`](id:read)**

Read the pin, return the debounced state.

**[`boolean high()`](id:high)**

`true` if the debounced signal is `HIGH`.

**[`boolean low()`](id:low)**

`true` if the debounced signal is `LOW`. This is a convenience method mainly intended for normally-open pushbuttons. `.low()` means the pushbutton is being held down.

**[`boolean changing()`](id:changing)**

`true` if the debounced signal changed state *as a result of the most recent `read()`.

**[`boolean falling()`](id:falling)**

`true` if the debounced signal changed from `HIGH` to `LOW` as a result of the most recent `read()`. In the case of a pushbutton, this means that the button was pressed.

**[`boolean rising()`](id:rising)**

`true` if the debounced signal changed from `LOW` to `HIGH` as a result of the most recent `read()`. In the case of a pushbutton, this means that the button was released.

**[`boolean readChanging()`](id:readChanging)**

Perform a `read()`, then return `true` if the debounced signal changed state as a result.

**[`boolean readFalling()`](id:readFalling)**

Perform a `read()`, then return `true` if the debounced signal went from `HIGH` to `LOW` as a result.

**[`boolean readRising()`](id:readRising)**

Perform a `read()`, then return `true` if the debounced signal went from `LOW` to `HIGH` as a result.
