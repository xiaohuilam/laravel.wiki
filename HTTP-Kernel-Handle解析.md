# Kernel Handle

`App\Http\Kernel` 继承自 `Illuminate\Foundation\Http\Kernel` 类，所以本文章的分析主要集中在 [app/Http/Kernel.php](https://github.com/xiaohuilam/laravel/blob/master/app/Http/Kernel.php) 和 [vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php](https://github.com/laravel/framework/blob/5.7/src/Illuminate/Foundation/Http/Kernel.php) 两个类中

## __construct 解析

因为 `App\Http\Kernel` 没有 __construct 方法，所以穿透到了 `Illuminate\Foundation\Http\Kernel` 的 __construct：
```php

    /**
     * Create a new HTTP kernel instance.
     *
     * @param  \Illuminate\Contracts\Foundation\Application  $app
     * @param  \Illuminate\Routing\Router  $router
     * @return void
     */
    public function __construct(Application $app, Router $router)
    {
        $this->app = $app;
        $this->router = $router;

        $router->middlewarePriority = $this->middlewarePriority;

        foreach ($this->middlewareGroups as $key => $middleware) {
            $router->middlewareGroup($key, $middleware);
        }

        foreach ($this->routeMiddleware as $key => $middleware) {
            $router->aliasMiddleware($key, $middleware);
        }
    }
```

首先是此方法传入参数的 ` __construct(Application $app, Router $router)` 声明，这里恰好使用了 Laravel 容器的依赖注入(Dependency Injection，Inversion of Control的一种)设计。具体的在本篇不讲述，可参见本篇末尾的单独分析的链接的文章。 
 
执行到 __construct 时， `Illuminate\Foundation\Application` 容器会将 `Illuminate\Foundation\Application`（即应用容器自身）和 `Illuminate\Routing\Router` 注入到方法内。然后逻辑代码将两个对象赋给 `App\Http\Kernel` 的 `$this` 属性中。
 
然后将  `Illuminate\Foundation\Http\Kernel` 的 $middlewarePriority 属性
```
    /**
     * The priority-sorted list of middleware.
     *
     * Forces the listed middleware to always be in the given order.
     *
     * @var array
     */
    protected $middlewarePriority = [
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \Illuminate\Auth\Middleware\Authenticate::class,
        \Illuminate\Session\Middleware\AuthenticateSession::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        \Illuminate\Auth\Middleware\Authorize::class,
    ];
```

赋值给 `Illuminate\Routing\Router` 的 $middlewarePriority 属性

根据其注释，此属性是强制对 middleward 中间件执行顺序进行排序的作用。

在后面将 `App\Http\Kernel` 中声明的 [`$middlewareGroup`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/app/Http/Kernel.php#L24-L44)

```php
    /**
     * The application's route middleware groups.
     *
     * @var array
     */
    protected $middlewareGroups = [
        'web' => [
            \App\Http\Middleware\EncryptCookies::class,
            \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
            \Illuminate\Session\Middleware\StartSession::class,
            // \Illuminate\Session\Middleware\AuthenticateSession::class,
            \Illuminate\View\Middleware\ShareErrorsFromSession::class,
            \App\Http\Middleware\VerifyCsrfToken::class,
            \Illuminate\Routing\Middleware\SubstituteBindings::class,
        ],
        'api' => [
            'throttle:60,1',
            'bindings',
        ],
    ];
```

在 `Illuminate\Foundation\Http\Kernel` 的 96-98行，调用 `Illuminate\Routing\Router` 的 [`middlewareGroup`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Routing/Router.php#L854-L866
) 方法，存到 $router 的 `$middlewareGroup` 中
```php
    /**
     * Register a group of middleware.
     *
     * @param  string  $name
     * @param  array  $middleware
     * @return $this
     */
    public function middlewareGroup($name, array $middleware)
    {
        $this->middlewareGroups[$name] = $middleware;
        return $this;
    }
```

紧接着，将 [`App\Http\Kernel`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/app/Http/Kernel.php#L46-L63)
```php
    /**
     * The application's route middleware.
     *
     * These middleware may be assigned to groups or used individually.
     *
     * @var array
     */
    protected $routeMiddleware = [
        'auth' => \App\Http\Middleware\Authenticate::class,
        'auth.basic' => \Illuminate\Auth\Middleware\AuthenticateWithBasicAuth::class,
        'bindings' => \Illuminate\Routing\Middleware\SubstituteBindings::class,
        'cache.headers' => \Illuminate\Http\Middleware\SetCacheHeaders::class,
        'can' => \Illuminate\Auth\Middleware\Authorize::class,
        'guest' => \App\Http\Middleware\RedirectIfAuthenticated::class,
        'signed' => \Illuminate\Routing\Middleware\ValidateSignature::class,
        'throttle' => \Illuminate\Routing\Middleware\ThrottleRequests::class,
        'verified' => \Illuminate\Auth\Middleware\EnsureEmailIsVerified::class,
    ];
```
的中间件，调用 `Illuminate\Routing\Router` 的 [`aliasMiddleware`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Routing/Router.php#L819-L831) 的方法，绑定到 $router 的 $middleware 中
```php
    /**
     * Register a short-hand name for a middleware.
     *
     * @param  string  $name
     * @param  string  $class
     * @return $this
     */
    public function aliasMiddleware($name, $class)
    {
        $this->middleware[$name] = $class;
        return $this;
    }
```

## handle 解析
[`Illuminate\Foundation\Http\Kernel::handle`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php#L105-L132
) 的代码：
```php
    /**
     * Handle an incoming HTTP request.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
     */
    public function handle($request)
    {
        try {
            $request->enableHttpMethodParameterOverride();

            $response = $this->sendRequestThroughRouter($request);
        } catch (Exception $e) {
            $this->reportException($e);

            $response = $this->renderException($request, $e);
        } catch (Throwable $e) {
            $this->reportException($e = new FatalThrowableError($e));

            $response = $this->renderException($request, $e);
        }

        $this->app['events']->dispatch(
            new Events\RequestHandled($request, $response)
        );

        return $response;
    }
```

调用到 `Symfony\Component\HttpFoundation\Request` 的 [`enableHttpMethodParameterOverride`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/symfony/http-foundation/Request.php#L638-L652) 方法
> 因为 `Illuminate\Http\Request` 继承自 `Symfony\Component\HttpFoundation\Request`  
> 且 `Illuminate\Http\Request` 未覆盖 enableHttpMethodParameterOverride 

```php
    /**
     * Enables support for the _method request parameter to determine the intended HTTP method.
     *
     * Be warned that enabling this feature might lead to CSRF issues in your code.
     * Check that you are using CSRF tokens when required.
     * If the HTTP method parameter override is enabled, an html-form with method "POST" can be altered
     * and used to send a "PUT" or "DELETE" request via the _method request parameter.
     * If these methods are not protected against CSRF, this presents a possible vulnerability.
     *
     * The HTTP method can only be overridden when the real HTTP method is POST.
     */
    public static function enableHttpMethodParameterOverride()
    {
        self::$httpMethodParameterOverride = true;
    }
```

然后，调用 `Illuminate\Foundation\Http\Kernel` 的 [`sendRequestThroughRouter`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php#L134-L152
)
```php
    /**
     * Send the given request through the middleware / router.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
     */
    protected function sendRequestThroughRouter($request)
    {
        $this->app->instance('request', $request);

        Facade::clearResolvedInstance('request');

        $this->bootstrap();

        return (new Pipeline($this->app))
                    ->send($request)
                    ->through($this->app->shouldSkipMiddleware() ? [] : $this->middleware)
                    ->then($this->dispatchToRouter());
    }
```

通过第[142](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php#L142)行的 `$this->app->instance('request', $request)` ， 
将 `$request` 注入进 `Illuminate\Foundation\Application` 容器。 
 
第[144](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php#L144)行的 `Facade::clearResolvedInstance('request')` ，将门面类中的 `request` 数据清理掉
[`Illuminate\Support\Facades\Facade::clearResolvedInstance`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Support/Facades/Facade.php#L164-L173
) 代码为：
```php
    /**
     * Clear a resolved facade instance.
     *
     * @param  string  $name
     * @return void
     */
    public static function clearResolvedInstance($name)
    {
        unset(static::$resolvedInstance[$name]);
    }
```

## Bootstrap 解析

然后[146](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php#L146)行，调用 `Illuminate\Foundation\Http\Kernel` 的 [`bootstrap`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php#L154-L164
) 方法
```php
    /**
     * Bootstrap the application for HTTP requests.
     *
     * @return void
     */
    public function bootstrap()
    {
        if (! $this->app->hasBeenBootstrapped()) {
            $this->app->bootstrapWith($this->bootstrappers());
        }
    }
```

第[161](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php#L161)执行到容器的 [`hasBeenBootstrapped`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Application.php#L249-L257
) 方法
```php
    /**
     * Determine if the application has been bootstrapped before.
     *
     * @return bool
     */
    public function hasBeenBootstrapped()
    {
        return $this->hasBeenBootstrapped;
    }
```

第162实际得到这个数组 [`Illuminate\Foundation\Http\Kernel::$bootstrappers`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Http/Kernel.php#L31-L43)

```php
    /**
     * The bootstrap classes for the application.
     *
     * @var array
     */
    protected $bootstrappers = [
        \Illuminate\Foundation\Bootstrap\LoadEnvironmentVariables::class,
        \Illuminate\Foundation\Bootstrap\LoadConfiguration::class,
        \Illuminate\Foundation\Bootstrap\HandleExceptions::class,
        \Illuminate\Foundation\Bootstrap\RegisterFacades::class,
        \Illuminate\Foundation\Bootstrap\RegisterProviders::class,
        \Illuminate\Foundation\Bootstrap\BootProviders::class,
    ];
```

然后将数组做为参数，执行 [`Illuminate\Foundation\Http\Kernel::bootstrapWith`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Application.php#L193-L210)
```php
    /**
     * Run the given array of bootstrap classes.
     *
     * @param  array  $bootstrappers
     * @return void
     */
    public function bootstrapWith(array $bootstrappers)
    {
        $this->hasBeenBootstrapped = true;
        foreach ($bootstrappers as $bootstrapper) {
            $this['events']->fire('bootstrapping: '.$bootstrapper, [$this]);
            $this->make($bootstrapper)->bootstrap($this);
            $this['events']->fire('bootstrapped: '.$bootstrapper, [$this]);
        }
    }
```

然后结果就是依次执行
* `\Illuminate\Foundation\Bootstrap\LoadEnvironmentVariables`
* `\Illuminate\Foundation\Bootstrap\LoadConfiguration`
* `\Illuminate\Foundation\Bootstrap\HandleExceptions`
* `\Illuminate\Foundation\Bootstrap\RegisterFacades`
* `\Illuminate\Foundation\Bootstrap\RegisterProviders`
* `\Illuminate\Foundation\Bootstrap\BootProviders`

这些 Bootstrap 类的 bootstrap 方法

* [`\Illuminate\Foundation\Bootstrap\LoadEnvironmentVariables::bootstrap()`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/LoadEnvironmentVariables.php#L13-L35)
* [`\Illuminate\Foundation\Bootstrap\LoadConfiguration::bootstrap()`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/LoadConfiguration.php#L14-L52)
* [`\Illuminate\Foundation\Bootstrap\HandleExceptions::bootstrap()`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/HandleExceptions.php#L22-L43)
* [`\Illuminate\Foundation\Bootstrap\RegisterFacades::bootstrap()`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/RegisterFacades.php#L12-L28)
* [`\Illuminate\Foundation\Bootstrap\RegisterProviders::bootstrap()`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/RegisterProviders.php#L9-L18)
* [`\Illuminate\Foundation\Bootstrap\BootProviders::bootstrap()`](https://github.com/xiaohuilam/laravel/blob/d081c918b7e582ec5b3f94316f44834466cec37d/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/BootProviders.php#L9-L18)


上面列出的清单中，分别作用为


| 类 | 作用 |
| --- | --- |
| `\Illuminate\Foundation\Bootstrap\LoadEnvironmentVariables` | 加载环境变量 |
| `\Illuminate\Foundation\Bootstrap\LoadConfiguration` | 加载config |
| `\Illuminate\Foundation\Bootstrap\HandleExceptions` | 错误处理者 |
| `\Illuminate\Foundation\Bootstrap\RegisterFacades` | 注册门面类 |
| `\Illuminate\Foundation\Bootstrap\RegisterProviders` | 注册服务提供者|
| `\Illuminate\Foundation\Bootstrap\BootProviders` | 启动服务提供者 |


其中最后两项在 laravel 请求的生命周期中是至关重要的，我们将在后续文章中重点讲解。