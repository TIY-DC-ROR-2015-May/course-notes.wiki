```  def test_creating_hashes
    empty_hash = Hash.new
    assert_equal Hash, empty_hash.class
    assert_equal({}, empty_hash)
    assert_equal 0, empty_hash.size
  end
 ```
There are two ways to make a new hash; ```Hash.new``` and ```{}``` 
Both will have a default size of 0.

```
  def test_hash_literals
    hash = { :one => "uno", :two => "dos" }
    assert_equal 2, hash.size
  end
```

Hash size counts the number of key-value pairs.

```
  def test_accessing_hashes
    hash = { :one => "uno", :two => "dos" }
    assert_equal "uno", hash[:one]
    assert_equal "dos", hash[:two]
    assert_equal nil, hash[:doesnt_exist]
  end 
```

If you want to get to a particular value in a hash, then you put the key inside the square brackets. If you search for a key that does not exist, it will return nil.


```def test_accessing_hashes_with_fetch
    hash = { :one => "uno" }
    assert_equal "uno", hash.fetch(:one)
    assert_raise(KeyError) do
      hash.fetch(:doesnt_exist)
    end
  end 
```

However, if you use the ```fetch``` method (instead of square brackets) and search for a key that does not exist, it will raise a KeyError. So if you want to be alerted when a key does not exist in the hash, you may want to use ```fetch```.


```  def test_changing_hashes
    hash = { :one => "uno", :two => "dos" }
    hash[:one] = "eins"

    expected = { :one => "eins", :two => "dos" }
    assert_equal expected, hash 
end
```

If you want to change a value within the hash, you use the square brackets around the key, and then use the single equal sign to assign the new value. 

