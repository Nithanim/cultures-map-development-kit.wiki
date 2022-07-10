* If you have more than four players, should define big AI players in the editor because it is a lot easier to define the small amount of humans and buildings of the other players by hand.

* Make a separate file for the extracted static objects and include it in your `map.ini`.
Define only non-special stuff in the editor.
Now you can blindly copy the StaticObjects category from the `extracted.ini` and overwrite the previously created separate file with it.
This allows easy updating of stuff without really having to think about it.
