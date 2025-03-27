Purpose:
To ensure a consistent style in web development and apply best practices

The first rule
We write code for humans. The compiler will be happy with any hard-to-read code but others (and yourself in 6 months) will want code that is easy to understand and work with. As examples, clever deeply nested LINQ and neat abstractions might feel good in the moment, but might not be the best choice.

# Naming
General
Don't abbreviate, ie don't use myScrtInCode
Be clear but don't go java crazy as in MyClassThatHandlesSendingRequestsToServers

# Method/Class names
Use standard PascalCasing, ie MyClass and GetSecretValue()
Variables and arguments
Do use camel case, such as mySecretInCode
For private variables, prefix with underscore: int _mySpeed
For static variables, prefix with s+underscore: MyObject s_instance
Interfaces
If you really need one, prefix with I as in IAwesomeFace

# Var
Generally avoid but has some uses:

Good usage
Not having to repeat type twice on a single line:
var _myStuff = new List<string>;

Bad usage
Everything else where you can't easily understand the type at a fast glance, such as getting return values from methods.
Examples

var result = DoStuff(); // what is the return type?
var num = 10; // sure it is an integer, but maybe you really wanted a float
foreach(var h in _stuff) // what type is var?
Get/Set
Use them.
A common pattern is to make the setter private to only allow read access:


private int _speed;
public int Speed { get; private set; }


# Comments
Generally use // over /* */
For Visual Studio users, learn to love ctrl+k+c and ctrl+k+u to comment and uncomment blocks of code (feel free to add shortcuts for other editors)
Don't put comments at the end of a line
Do put comments at the top of a .cs file describing the purpose/intent of the code within


# Formatting

Please use a code formatter so the whole code base has the same formatting. You can download Prettier extension for vscode.
Microsoft did the right thing - { } goes on their own lines
As in:


for(int i=0; i<10; i++)
{
    OutputNumber(i);
    Log("We outputted " + i);
}
For one liners recommend is to do without them
As in:


for(int i=0; i<10; i++)
    SpawnRocket();
But don't mix
Don't do this:


if(overpowered)
    Nerf();
else
{
    DoLowDamage()
    CheckForReload()
}


Variable and member order
Constants
Static Variables
Serialized Fields
Public Variables
Private Variables
Properties
