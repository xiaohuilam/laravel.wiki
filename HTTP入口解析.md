# HTTP入口解析

## public/index.php Part 1

在 `public/index.php` 中第 [11-25行]
```php
/*
|--------------------------------------------------------------------------
| Register The Auto Loader
|--------------------------------------------------------------------------
|
| Composer provides a convenient, automatically generated class loader for
| our application. We just need to utilize it! We'll simply require it
| into the script here so that we don't have to worry about manual
| loading any of our classes later on. It feels great to relax.
|
*/
require __DIR__.'/../vendor/autoload.php';
```

逻辑为，引入 `../vendor/autoload.php`，即 `composer` 产生的 `vendor/autoload.php`。 

接着第 [26-39行]
```php
/*
|--------------------------------------------------------------------------
| Turn On The Lights
|--------------------------------------------------------------------------
|
| We need to illuminate PHP development, so let us turn on the lights.
| This bootstraps the framework and gets it ready for use, then it
| will load up this application so that we can run it and send
| the responses back to the browser and delight our users.
|
*/
$app = require_once __DIR__.'/../bootstrap/app.php';
```

这里面做的事情不少，具体的我们看 `bootstrap/app.php` 的代码。

## bootstrap/app.php 浅析

在第 [3-16行]
```php
/*
|--------------------------------------------------------------------------
| Create The Application
|--------------------------------------------------------------------------
|
| The first thing we will do is create a new Laravel application instance
| which serves as the "glue" for all the components of Laravel, and is
| the IoC container for the system binding all of the various parts.
|
*/
$app = new Illuminate\Foundation\Application(
    realpath(__DIR__.'/../')
);
```

这是 `Laravel` 框架内为数不多的直接 `new` 出来的对象，也就是应用对象，此对象继承于 `Illuminate\Container\Container` 也就是容器对象，所以， `Laravel` 框架中的容器对象一般就是指的 `Illuminate\Foundation\Application` 对象。  

在第 [18-42行]
```php
/*
|--------------------------------------------------------------------------
| Bind Important Interfaces
|--------------------------------------------------------------------------
|
| Next, we need to bind some important interfaces into the container so
| we will be able to resolve them when needed. The kernels serve the
| incoming requests to this application from both the web and CLI.
|
*/
$app->singleton(
    Illuminate\Contracts\Http\Kernel::class,
    App\Http\Kernel::class
);
$app->singleton(
    Illuminate\Contracts\Console\Kernel::class,
    App\Console\Kernel::class
);
$app->singleton(
    Illuminate\Contracts\Debug\ExceptionHandler::class,
    App\Exceptions\Handler::class
);
```

第[45-55行]
```
/*
|--------------------------------------------------------------------------
| Return The Application
|--------------------------------------------------------------------------
|
| This script returns the application instance. The instance is given to
| the calling script so we can separate the building of the instances
| from the actual running of the application and sending responses.
|
*/
return $app;
```
这里的singleton是 `public/index.php` 中，用 `Illuminate\Contracts\Http\Kernel` 能注入后取出 `App\Http\Kernel` 的关键。

浅析： 
在前面 public/index.php 中，因为将返回值通过 `$app = require_once __DIR__.'/../bootstrap/app.php';` 的方式赋值给了$app。


## public/index.php Part 2

在 `public/index.php` 第 52 行
```php
$kernel = $app->make(Illuminate\Contracts\Http\Kernel::class);
```

这里调用了 `Illuminate\Foundation\Application` 的 make 方法（具体解析请见本篇结尾的链接），获得了 http 处理器 ( `$kernel` )

然后第 54-56 行
```php
$response = $kernel->handle(
    $request = Illuminate\Http\Request::capture()
);
```

先用 `Illuminate\Http\Request::capture()` 抓出一个 `Illuminate\Http\Request` HTTP请求对象（capture解析请见本篇结尾的链接）。 

然后交给 `App\Http\Kernel` 的 `handle` 方法进行处理，获得 $response (`Illuminate\Http\Request` 对象)。

最后，在第 58-60行
```php
$response->send();

$kernel->terminate($request, $response);
```

调用 Illuminate\Http\Response 的 send 方法，将响应的状态码/头/内容返回给客户端(浏览器)，具体过程可见本篇末尾的引用。
 
 
 
---
 * `Illuminate\Foundation\Application` 的 make 方法解析请见 [TODO]
 * `App\Http\Kernel` 的 handle 方法解析请见 [#02. Kernel Handle解析](https://github.com/xiaohuilam/laravel/issues/2)
 * `App\Http\Kernel` 的 terminate 方法解析请见 [TODO]
