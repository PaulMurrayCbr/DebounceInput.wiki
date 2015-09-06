`DebounceFilter` is the impementation of the debounce algorithm. For a discussion of how the algorithm works, see [[Algorithm]].

You would not normally use this class directly, using `[[DebouncedInput]]` instead. But if your input is coming from something other than a pin, then using this class directly is an option.

# Constructors

**[`DebounceFilter()`](id:DebounceFilter)**

Construct a `DebounceFilter`, initialising its state to `false`.

**[`DebounceFilter(boolean initialState)`](id:DebounceFilter-boolean)**

Construct a `DebounceFilter`, initialising its state to `initialState`.

# Methods

**[`void addSample(boolean sample)`](id:addSample)**

Add a raw sample to the filter. The sample may be ignored to keep the filter behaviour consistent over time, but the 'changing' bit will still be updated.

**[`void forceSample(boolean sample)`](id:forceSample)**

Add a raw sample to the filter, ignoring the time-based filtering.

**[`state()`](id:state)**

Get the debounced signal.

**[`stateChanged()`](id:stateChanged)**

True if the debounced signal changes as a result of the most recent sample.

**[`reset(boolean state)`](id:reset)**

Reset the filter to the given state. This has the effect of saturating the filter. `stateChanged` will return false irrespective of whether the reset caused the state to change.
