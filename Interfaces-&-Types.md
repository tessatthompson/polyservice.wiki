## Service
```
interface method{
	controller?: controller;
	name: string;
	middleware?:middleware|middleware[];
	arguments?: {[name:string]: polyarg};
	callback(...args:any):any;
}

export interface service{
	controller?: controller | controller[];
	version?: string;
	name: string;
	method: method[];
}

export type polyarg = {
	type?:string;
	ensure?:(obj:any) => boolean|any;
}

export interface ensurefail {
	blame:{culprit:any; type:string, expected:string, key?:string}
	toString():string;
}
```
## Middleware
```
interface middleware{
	controller?: controller
	namespace?: string | string[]
	callback: Function
}
```
## Plugins
```
interface polyplugin {
	execute(polyservice:polyservice):void		
}
```

## Controllers
```
interface controller{
	name: string;
	init(options?:controllerOptions): void;
	bind(service:service): void;
	middleware(middleware:middleware): void;
}

interface controllerOptions{
	[option:string]:any
}

```

## Error & Result
```
interface polyerror{
    errorCode: number
    errorName: string
    errorResponse: number
    errorDescription: string
}

interface result{
    error?: polyerror 
    code: any
    message: any
}
```
## Polyservice Framework
```
interface polyservice{
	register(module:service | controller): void;
	use(middleware:middleware|any): void;
	plugin(plugin:polyplugin):void;
	bind():void;
	init(options?:controllerOptions, startCallback?:Function):void;
	services():service[];
	controllers():controller[];
	middlewares():middleware[];
}
```
