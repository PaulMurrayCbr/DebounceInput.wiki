DebounceInput is a library for the Arduino IDE for debouncing digital inputs (buttons, switches).

The debounce algorithm is based on cactusjack's [Elegant debouncing solution with software Schmitt trigger emulation](http://forum.arduino.cc/index.php?topic=125297).

See [[Usage]] for a quick-start. 

Features:

- Small

	The DebouncedButton class has a sizeof 5. The underlying filter class has a sizeof 3.

- Fast

	The class does not use delay() to sample the input. The algorithm itself uses bit-fiddling and integer math to implement the filter algorithm - no floating point arithmetic.
	
- Easy to use for the usual case.

	Detecting a 'button down' event is a one-liner. See [[Usage]].
	
- Works pretty well

	cactusjack's algorithm simulates a RC low-pass filter and trigger. Further refinements are discussed in [[Algorithm]].


	
	