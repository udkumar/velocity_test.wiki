Welcome to the velocity_test wiki!

# Exercice 01

>I have created own map method in three ways. Please check below output with all three methods

    class Array
     def my_map_1
      return enum_for(__callee__) unless block_given?
      inject([]) {|acc, el| acc << yield(el) }
     end

     def my_map_2(&block)
      result = []
      each do |element|
       result << block.call(element)
      end
      result
     end

     alias_method :my_map_3, :map
    end

> Method call as below 

    > [1,2,3].my_map_1(&:to_s)
    => ["1", "2", "3"]
    > [1,2,3].my_map_2(&:to_s)
    => ["1", "2", "3"]
    > [1,2,3].my_map_3(&:to_s)
    => ["1", "2", "3"]

    [1,2,3].my_map_1 do |x|
     x + 1
    end
    => [2,3,4]

    [1,2,3].my_map_2 do |x|
     x + 1
    end
    => [2,3,4]

    [1,2,3].my_map_3 do |x|
     x + 1
    end
    => [2,3,4]