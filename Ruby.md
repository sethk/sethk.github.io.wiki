# Ruby

## Test Methods

Why I prefer using ``def test_method_name`` to the DSL version, ``test "method name" do``:
* You can copy and paste the method name from minitest output into:
  * The debugger
  * The argument of Vi's ``:ta`` command
* It's actually more typing. Isn't that the point of syntax sugar‽