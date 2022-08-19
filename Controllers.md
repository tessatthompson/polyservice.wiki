# What are controllers
As suggested in the name controllers in polyservice control the input and output of data through your application. It is the controller's job to collect, format, and typecheck incoming and outgoing data. In addition to data control controllers are also responsible for building out events, http routes, cli commands ect.



# How Controllers are used
Control data format
Sets up middleware

Controllers are used by the services 
Controllers use services to define callbacks and arguments

# Create a controller
controller interface requires the following 

```
export interface controller{
	name: string;
	init(options?:controllerOptions): void;
	bind(service:service): void;
	middleware(middleware:middleware): void;
}

export interface controllerOptions{
	[option:string]:any
}

export function instanceOfController(object:any): object is controller {
	return 'middleware' in object; 
}
```
`middleware` this function is called every time the framework's `use` function is called and once more before init with late load middlewares 

`bind` this is used to bind the services to the controller recommended to build routing here as this is called on the framework's `register` 
function and once more before start with any late load services (services that do not fully define their object)

`init` this is the last function to be called and passed any required options to the controller (example http server)

`name` the name field is used for debugging and logging but is required