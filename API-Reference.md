# Type Validation 

## invoke

`function invoke(method:method, data:any):any;`


the invoke function can be called by controllers as a way to invoke the callback on a method while doing type checking and passing "data" in the correct order to the callback function

it does this by looking at the expected argument of the function and attempting to get that key out of the data object. this means the function arguments must be the same name as the polyargs

## validate 

`function validate(method:method, data:{[index:string]:any}):boolean|ensurefail;`

Validate will attempt to validate all arguments on a given method

## ensure

`function ensure(argument:polyarg, against:any, key?:string):boolean|ensurefail|any;`

ensure will typecheck the passed polyarg against the pass data, if there is a custom ensure function passed with the polyarg that function will be ran instead. This allows for custom type checking.

