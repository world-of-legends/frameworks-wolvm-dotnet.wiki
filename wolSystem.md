# wolSystem Framework v0.8.0
**wolSystem** - is framework where:
* _Add expressions for work with console_
* _Add base expressions (for example 'sleep')_
* _Add expressions for work with files - from 0.8.0 framework version_
## Classes
## Expressions
1. **PrintExpression** - `print` - Print value to console - `print : <Hello World:string>;`
2. **InputExpression** - `input` - Read value from console - `print : (input);`
3. **SleepExpression** - `sleep` - Stop the program on .. milliseconds - `sleep : <1000:int>;`
4. **ConsoleBgExpression** - `consolebg` - Set or get background of console - `consolebg : <12:int>;`
5. **ConsoleTitleExpression** - `consoletitle` - Set or get title of console - `consoletitle : <My First Program on WoL VM:string>;`
6. **ConsoleClearExpression** - `clear` - Clear console - `clear;`
7. **ReadKeyExpression** - `readkey` - Read key and if argument is true - return char of inputed key, if argument is false - return code of inputed key. If this expression haven't arguments - return null - `print : <Inputed key :string>, (readkey : true);`
8. **ExitExpression** - `exit` - Exit from the program with ... value - `exit : <0:int>;`
9. **RandomExpression** - `random` - Generate pseudorandom numbers. If expression havent arguments - generate double from 0.0 until 1.0. If expression have one argument - generate integer from 0 until ... - `random : <100:int>;`

While so!