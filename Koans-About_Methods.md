```def my_global_method(a,b)
  a + b
end```

Creates a global method that takes two inputs a and b and returns the sum of the two, global means it can be called from anywhere.

    class AboutMethods < Neo::Koan

    def test_calling_global_methods
      assert_equal 5, my_global_method(2,3)
    end

    def test_calling_global_methods_without_parentheses
      result = my_global_method 2, 3
      assert_equal 5, result
    end
This shows that from inside the class the global method can be called.  It is also showing that it's not always essential have parentheses around the arguements.  

 ``` # (NOTE: We are Using eval below because the example code is
  # considered to be syntactically invalid).
  def test_sometimes_missing_parentheses_are_ambiguous
    eval "assert_equal 5, my_global_method 2, 3 " # ENABLE CHECK
    #
    # Ruby doesn't know if you mean:
    #
    #   assert_equal(5, my_global_method(2), 3)
    # or
    #   assert_equal(5, my_global_method(2, 3))
    #
    # Rewrite the eval string to continue.
    #
  end```
This is showing that in this case the parentheses are required because you are essentially calling a method within an argument.  Without the parentheses it could mean either of these things, 
1 - assert_equal has 3 arguments and my_global_method has 1 
2 - assert_equal has two arguments and my_global_method had 2 arguments

```  # NOTE: wrong number of arguments is not a SYNTAX error, but a
  # runtime error.
  def test_calling_global_methods_with_wrong_number_of_arguments
    exception = assert_raise(ArgumentError) do
      my_global_method
    end
    assert_match(/0 for 2/, exception.message)

    exception = assert_raise(ArgumentError) do
      my_global_method(1,2,3)
    end
    assert_match(/3 for 2/, exception.message)
  end```
You need to have the right number of arguments when calling a method.  my_global_method (a,b) needs two arguments and it will raise and error if you give it exactly two.

```  # ------------------------------------------------------------------

  def method_with_defaults(a, b=:default_value)
    [a, b]
  end

  def test_calling_with_default_values
    assert_equal [1, :default_value], method_with_defaults(1)
    assert_equal [1, 2], method_with_defaults(1, 2)
  end```
You can assign a default value to an argument that will be assigned to the argument if you don't assign it.  If you give only 1 argument it will assign the default value to the other, but if you give two arguments  it will use the ones given and ignore the default.
```  # ------------------------------------------------------------------

  def method_with_var_args(*args)
    args
  end

  def test_calling_with_variable_arguments
    assert_equal Array, method_with_var_args.class
    assert_equal [], method_with_var_args
    assert_equal [:one], method_with_var_args(:one)
    assert_equal [:one, :two], method_with_var_args(:one, :two)
  end```
You can use the splat * if you are going to have a variable number of arguments.  This will handle no or many arguments.

 ``` # ------------------------------------------------------------------

  def method_with_explicit_return
    :a_non_return_value
    return :return_value
    :another_non_return_value
  end

  def test_method_with_explicit_return
    assert_equal :return_value, method_with_explicit_return
  end```
When you use the explicit return key word, that is what will get returned anything past the return statement doesn't get evaluated.

```  # ------------------------------------------------------------------

  def method_without_explicit_return
    :a_non_return_value
    :return_value
  end

  def test_method_without_explicit_return
    assert_equal :return_value, method_without_explicit_return
  end```
If you don't give an explicit return, the method will return the last thing that was evaluated.

```  # ------------------------------------------------------------------

  def my_method_in_the_same_class(a, b)
    a * b
  end

  def test_calling_methods_in_same_class
    assert_equal 12, my_method_in_the_same_class(3,4)
  end

  def test_calling_methods_in_same_class_with_explicit_receiver
    assert_equal 12, self.my_method_in_the_same_class(3,4)
  end```
You can just call another method from inside your class, or you can call it on self (self is the class).  Either of these will work it will call the method.
  ```# ------------------------------------------------------------------

  def my_private_method
    "a secret"
  end
  private :my_private_method

  def test_calling_private_methods_without_receiver
    assert_equal "a secret", my_private_method
  end

  def test_calling_private_methods_with_an_explicit_receiver
    exception = assert_raise(NoMethodError) do
      self.my_private_method
    end
    assert_match /private method/, exception.message
  end```
When you make a private method you can't call it on an explicit receiver.

  ```# ------------------------------------------------------------------

  class Dog
    def name
      "Fido"
    end

    private

    def tail
      "tail"
    end
  end

  def test_calling_methods_in_other_objects_require_explicit_receiver
    rover = Dog.new
    assert_equal "Fido", rover.name
  end

  def test_calling_private_methods_in_other_objects
    rover = Dog.new
    assert_raise(NoMethodError) do
      rover.tail
    end
  end
end ```
Outside of the class you can call public methods on an explicit receiver, but not a private method.  Private methods can not be seen outside the class.