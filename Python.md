# Robot Name

* Use class methods for responsibilities at the class level: https://github.com/paulghaddad/exercism/blob/master/python/robot-name/robot_name.py#L11
* Named Imported functions from other modules for clarity in your program: https://github.com/paulghaddad/exercism/blob/master/python/robot-name/robot_name.py#L3
* Call a class method from within an instance method: https://github.com/paulghaddad/exercism/blob/master/python/robot-name/robot_name.py#L22

# Reverse String

* Make use of the `operator` package when using functional methods such as reduce: https://github.com/paulghaddad/exercism/blob/master/python/robot-name/robot_name.py#L22
Space Age
* Use `set_attr` to dynamically set attributes

# Bob

* You can use `ands` and `ors` to replace conditionals, and it’s often much less code

# Rotational Cipher

* Instead of trying to rotate each character individually in a string, build a translation mapping up front, then use the mapping to translate the string.
* The mapping can be created using `str.maketrans` and then `str.translate`; using `zip` to build a 1-to-1 mapping is very useful

# Acronym

* **TODO: Deep dive into generators: Quick Python p. 122 and Serious Python Ch. 8**, and redo this exercise with a generator.


