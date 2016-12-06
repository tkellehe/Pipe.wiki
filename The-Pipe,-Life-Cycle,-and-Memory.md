## The Memory

The __Memory__ for _Pipe_ is an "infinite" two-dimensional array that persists through the execution of the program. This is helpful when there is a need to save off some work as a place holder, just don't forget where you put it!

## Execution

Before we can start on the __Pipe__, we need to first look at the life cycle of _Pipe_. _Pipe_ first passes over the text creating tokens. These tokens are chained together where each token has a single parent, but could have multiple branches. When a token is created it instantiates a command (instruction set) which can be _JavaScript_ (if using the _js_ parser) or another _Pipe_ script (which will also get turned into tokens). This means that if a token cannot be created given some text, _Pipe_ will consider that as the end of the script.

## The Pipe
The __Pipe__ can be viewed as a stack that each token can act on. But, what is really happening is the chain of tokens created by the parser has a queue coming in and a queue going out which are linked together moving data through. This is why I like to call it a pipe rather than a stack even though the analogy still applies. By having it like this, allows for the following programs to have two different behaviors:

[SNIPPET](https://tkellehe.github.io/Pipe/?input=Hello%20World&code=%2C%5B-%5D)
```
,[-]
```
> __OUTPUT__
> ```
> Hello World
> ```

[SNIPPET](https://tkellehe.github.io/Pipe/?input=Hello%20World&code=%2C%5B-%5D%5C)
```
,[-] 
```
> __OUTPUT__
> ```
> dlroW olleH
> ```

__Note__: There is a space at the end of the second program.

The reason why the two scripts are different is because of the __NOP__ space at the end of the program. When a token is at the end of the script it immediately moves whatever is in the pipe into stdout. So, the first program removes a character from the front then immediately prints it to the screen. While the other buffers up the letters. This means we have the tools to reverse a string:

[SNIPPET](https://tkellehe.github.io/Pipe/?input=Hello%20World&code=%2C%5B-%5D%7B%2B%7D.)
```
,[-]{+}.
```
> __OUTPUT__
> ```
> dlroW olleH
> ```

Since _Pipe_ does not work without a __Pipe__, there must be at least one token within the start of the script for it to even execute. So, the smallest program and simplest program would be a __NOP__ like the space character.

[SNIPPET](https://tkellehe.github.io/Pipe/?input=Hello%20World&code=%20)
```
 
```
> __OUTPUT__
> ```
> dlroW olleH
> ```