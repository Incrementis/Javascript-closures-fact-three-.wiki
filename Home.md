# Welcome to the Javascript-closures-fact-three- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-closures-fact-two-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-variable-hoisting-/wiki)
***

Closures are not supported in all programming languages, but they are in Javascript. It seems to understand them, it is necessary to look at three facts about closures.

This is the third one and the others can be found here:
* [Fact One](https://github.com/Incrementis/Javascript-closures-fact-one-)
* [Fact Two](https://github.com/Incrementis/Javascript-closures-fact-two-)

Fact three says that a variable which is defined in an outer function can be updated. For example

```javascript
function anyFunction()
{
    //Similar to a member variable
    var varOutside = undefined;
    
    return {
        //Similar to methods
        setValue: function(newValue)
        {
            varOutside = newValue;
        },
        getValue: function()
        {
            return varOutside;
        }
    };
}

var myObject = anyFunction();
myObject.setValue(1000);//Updating value
console.log( myObject.getValue() );//Outputs 1000
```
# Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-closures-fact-three-/blob/master/wiki_images/Figure1.jpg)

The essential part of the program relevant to fact three is found in "**closures.js**".

The colored areas in the heading "_Get Features_" are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.
