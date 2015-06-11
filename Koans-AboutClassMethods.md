    `class AboutClassMethods < Neo::Koan`
      `class Dog`
      `end`
    
      `def test_objects_are_objects`
        `fido = Dog.new`
        `assert_equal true, fido.is_a?(Object)`
      `end`

Using the ```is_a?(type)``` will tell you what type of object the item is. In this case, we're asking whether ```fido``` is an object and ```fido``` is an object of the ```Dog``` class.

     `def test_classes_are_classes`
        `assert_equal true, Dog.is_a?(Class)`
      `end`

Similar to above, we're asking whether ```Dog``` is a class and it is.

     `def test_classes_are_objects_too`
    `    assert_equal true, Dog.is_a?(Object)`
      `end`

In Ruby, everything is an object, so a class is a type of object.

    `  def test_objects_have_methods`
        `fido = Dog.new`
        `assert fido.methods.size > 0`
      `end`

If all objects have methods, then the number of methods that ```fido``` has will always be greater than 0.

    `  def test_classes_have_methods`
        `assert Dog.methods.size > 0`
      `end`

Classes have methods because a class is an object and all objects have methods.

    `  def test_you_can_define_methods_on_individual_objects`
        `fido = Dog.new`
        `def fido.wag`
          `:fidos_wag`
        `end`
        `assert_equal :fidos_wag, fido.wag`
      `end`

     `def test_other_objects_are_not_affected_by_these_singleton_methods`
        `fido = Dog.new`
        `rover = Dog.new`
        `def fido.wag`
          `:fidos_wag`
        `end`

        `assert_raise(NoMethodError) do`
          `rover.wag`
        `end`
      `end`

We're creating a new method called ```fido.wag``` and it can only be called on the object ```fido```. We call methods on objects by following the object name with a period and the method name. Because the method created was called on ```fido```, the new ```Dog``` object called ```rover``` does not have a function called wag.

  # ------------------------------------------------------------------

    `  class Dog2`
        `def wag`
          `:instance_level_wag`
        `end`
      `end`

      `def Dog2.wag`
        `:class_level_wag`
      `end`

      `def test_since_classes_are_objects_you_can_define_singleton_methods_on_them_too`
        `assert_equal :class_level_wag, Dog2.wag`
      `end`

We can also create methods on classes since they are objects. We write them outside of the class so that the class can access them. The class written above only affects the ```Dog2``` class.

    `  def test_class_methods_are_independent_of_instance_methods`
        `fido = Dog2.new`
        `assert_equal :instance_level_wag, fido.wag`
        `assert_equal :class_level_wag, Dog2.wag`
      `end`

Because ```fido``` is an object of the ```Dog2``` class, it can only reach the wag function defined within the class, which is ```:instance_level_wag```. But if we call wag on the ```Dog2``` class, then we are calling on the ```:class_level_wag```.

  # ------------------------------------------------------------------

    `  class Dog`
        `attr_accessor :name`
      `end`

      `def Dog.name`
        `@name`
      `end`

      `def test_classes_and_instances_do_not_share_instance_variables`
        `fido = Dog.new`
        `fido.name = "Fido"`
        `assert_equal "Fido", fido.name`
        `assert_equal nil, Dog.name`
      `end`

We gave the object ```fido``` a name value of ```"Fido"```. But when we call the class level method on the ```Dog``` class, we haven't defined what the name is and the function itself returns the stored name, so it returns nil.
  # ------------------------------------------------------------------

     ` class Dog`
        `def Dog.a_class_method`
          `:dogs_class_method`
        `end`
      `end`

      `def test_you_can_define_class_methods_inside_the_class`
         `assert_equal :dogs_class_method, Dog.a_class_method`
      `end`

It is possible to define a method that applies to the class within the class. You can either call it on the name of the class or use ```self.a_class_method```.
  # ------------------------------------------------------------------

    `  LastExpressionInClassStatement = class Dog`
                                         `21`
                                        `end`

      `def test_class_statements_return_the_value_of_their_last_expression`
         `assert_equal 21, LastExpressionInClassStatement`
       `end`

In any given class, the class will return the value of the last expression.

  # ------------------------------------------------------------------

    `  SelfInsideOfClassStatement = class Dog`
                                     `self`
                                   `end`

      `def test_self_while_inside_class_is_class_object_not_instance`
        `assert_equal true, Dog == SelfInsideOfClassStatement`
      `end`

When working within a class, "self" is self-referential and not an instance.

  # ------------------------------------------------------------------

    `  class Dog`
        `def self.class_method2`
          `:another_way_to_write_class_methods`
        `end`
      `end`

      `def test_you_can_use_self_instead_of_an_explicit_reference_to_dog`
        `assert_equal :another_way_to_write_class_methods, Dog.class_method2`
      `end`

Similarly to above, we can use "self" to write methods on the object itself without needing to refer directly to the name of the class.

  # ------------------------------------------------------------------

    `  class Dog`
        `class << self`
          `def another_class_method`
            `:still_another_way`
          `end`
        `end`
      `end`

      `def test_heres_still_another_way_to_write_class_methods`
        `assert_equal :still_another_way, Dog.another_class_method`
      `end`

We use ```<<``` to shove the result or value of the left item into the right. So for this method, the last item returned is the outcome of the method ```another_class_method```, which is ```:still_anotehr_way```. Within the class definition, we are shoving this outcome, referred to as ```self```, into the class. So when we call the ```another_class_method```on the class ```Dog```, we return the last value, which is ```:still_another_way```.

  # THINK ABOUT IT:
  #
  # The two major ways to write class methods are:
  #   class Demo
  #     def self.method
  #     end
  #
  #     class << self
  #       def class_methods
  #       end
  #     end
  #   end
  #
  # Which do you prefer and why?
  # Are there times you might prefer one over the other?

  # ------------------------------------------------------------------

    `  def test_heres_an_easy_way_to_call_class_methods_from_instance_methods`
        `fido = Dog.new`
        `assert_equal :still_another_way, fido.class.another_class_method`
      `end`

    `end`

If we append ```.class``` to our object before calling on the class method, then we can call the instance methods on our classes.