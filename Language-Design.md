# Language Design

## Design Principles  
  1. Easy to learn by users
  2. Robust
  3. Easy to execute (code side)

## Language Basics
 - Way of storing data (local variables only, no persistent storage)? (Data is redstone/devstone current strength)
 - Way of outputting data to a side or sides.
 - Way of inputting data from a side or sides.
 - Boolean logic operations (redstone value 0 = false, 1-15 = true)
 - Arithmetic operations? (redstone 6 + redstone 2 = redstone 8)
 - No functions
 - Operations happen one line at a time (keeps tick count down while interpretting)
 - Block side naming
 - Comments

## Language Examples

### Simple Boolean Statement:
**C++ ish:** 

    bool up = left && right;  
    bool up = left || right;  
    bool up = left ^ right;  
    bool up = !left;  
    bool up = !left || right; // To match issue below, this is ((!left) || right);

**DevLang:**
  
    up = left and right;  
    up = left or right;  
    up = left xor right;  
    up = not left;  
    up = not left or right; // ISSUE: Is this a) ((!left) || right)   or b) (!(left or right))  Scoping may fix  

DevLang here shows that up is a variable we are making, though it has no type. All items should be treated as integer values and Boolean logic will follow 0 = false, and anything else is true. Up can be defined anywhere, but if you use the up variable before it has been initialized, this should throw a compilation error. All variables must be initialized before they are used.

There is a slight issue with more complicated statements. They will need some sort of scoping operator to allow for nested expressions to happen for clarity of compilation. I think that by default it should follow this simple rule: Left to Right. In the example above ```up = not left or right``` can have two meanings without the parentheses from the user. The "Left to Right" rule will mean it is the following:

 1) ```up``` is being defined as a new variable
 2) ```up``` is being assigned to the following expression
 3) ```not``` is being used on the next expression (unary) 
 4) ```left``` is base expression, therefore we rewind to find ```not```. Therefore we have a new base expression with the value of ```not left```
 5) ```or``` is a binary operator, left side of the operator is already defined (always since it is Left to Right rule)
 6) ```right``` is a base expression, therefore we rewind to find ```or``` which now has both sides of its expression. Therefore, we create a new base expression with the value ```(not left) or (right)```.
 7) Then we rewind once again and find the assignment to ```up```. 

This is pretty similar to most programming languages today. Some enhancements can be made like early out on OR and AND statements. If the first operand is true in an OR statement, there is no need to evaluate the rest of the line. Since there are no functions in this language, this is safe to do without getting into complex syntax. Similar to an AND statement. 

### No Inter-Operand Assignments

The following shall be disallowed:

    up = left and right;
    down = left and up;
    forward = left xor (up = right); // ERROR: cannot assign a variable in another statement. Variables must be assigned on their own line

Corrected (this could even be offered by the compiler as a solution if we really want to get fancy):

    up = left and right;
    down = left and up;
    up = right;
    forward = left xor up;

### Arithmetic Operations
Most will follow the above rules.
    
### Redstone Power
How can we just make redstone power in code?

    up = 15;
    up = Redstone.On;
    up = Redstone.Off;
    up = 0;
    up = 10;

### Goto and Label
Similar to functions, but is much easier to interpret. There isn't any scoping, just hopping to another point in the tree. How do we want to do labels? Do we call them labels? Do we not?

    go to line 3
    go to LoopBegin
    LoopBegin: // label
    
### Example Clock

    label INIT;
    x = 60; // clock will pulse every 60 ticks
    label LOOP;
    if x is greater than or equal to 0 
    then {
        x = x - 1;
        go to LOOP;
    }
    otherwise {
        up = Redstone.On;
        go to INIT;
    }
    
### Baked Operations
We could have baked functions that are hardcoded. Like ```Clock()```. It could take a number of ticks and then it will automatically do the pulse. Now we are getting into more complicated things and this basically would just feed itself back into Java directly to the do the function internals. Some things could work for it though. 
 - Clock
 - Pulse
 - ...
