> 总结: Facade 就是一个标记便捷的调用容器盛放对象的方法的设计。

一般的，`Facade` 类都继承于 [`Illuminate\Support\Facades\Facade`](https://github.com/xiaohuilam/laravel/blob/ca57c288f7825c42550333b613440cb4e824b3ad/vendor/laravel/framework/src/Illuminate/Support/Facades/Facade.php)。

比如 [`Illuminate\Support\Facades\Gate`](https://github.com/xiaohuilam/laravel/blob/ca57c288f7825c42550333b613440cb4e824b3ad/vendor/laravel/framework/src/Illuminate/Support/Facades/Gate.php) 这个门面：

```php
<?php
namespace Illuminate\Support\Facades;

use Illuminate\Contracts\Auth\Access\Gate as GateContract;

class Gate extends Facade
{
    /**
     * Get the registered name of the component.
     *
     * @return string
     */
    protected static function getFacadeAccessor()
    {
        return GateContract::class;
    }
}
```

代码中我们只需要留意 `getFacadeAccessor` 方法是在 `Illuminate\Support\Facades\Gate` 中定义的就好了。 
我们来分析 `Illuminate\Support\Facades\Facade`：

#### 魔术方法 part 1

首先我们来看末尾的 `__callStatic` 方法：
https://github.com/xiaohuilam/laravel/blob/ca57c288f7825c42550333b613440cb4e824b3ad/vendor/laravel/framework/src/Illuminate/Support/Facades/Facade.php#L206-L224
 
还记得 Facade 类我们是怎么调用的吗？ 
静态调用！比如 `Gate::allows()` 。 
因为在 Facade 类中定义了 `__callStatic` 魔术方法，所以只要静态调用了里面没有提供的方法，都会走到魔术方法里面。 
这个魔术方法内部有一个取出实例的调用：
```php
$instance = static::getFacadeRoot();
```
代码位于
https://github.com/xiaohuilam/laravel/blob/ca57c288f7825c42550333b613440cb4e824b3ad/vendor/laravel/framework/src/Illuminate/Support/Facades/Facade.php#L123-L131

前面，我们留意了 `static::getFacadeAccessor()` 是位于 `Illuminate\Support\Facades\Gate` 中的，而 `static::getFacadeAccessor()` 运行后作为参数给了 `static::resolveFacadeInstance()`，后者实现为
https://github.com/xiaohuilam/laravel/blob/ca57c288f7825c42550333b613440cb4e824b3ad/vendor/laravel/framework/src/Illuminate/Support/Facades/Facade.php#L145-L162

#### 总结 `getFacadeRoot` 的逻辑大概为

1. 判断 `static::getFacadeAccessor()` 返回是否对象，如果对象则直接使用。
2. 在 `Facade::$resolvedInstance` 数组中尝试根据 `$name` 取出对象，避免多次调用时，每次都取。
3. 从 `Illuminate\Foundation\Container\Application` 容器取出对象。

#### 魔术方法 part 2

拿到 `$instance` 后，先验证 `$instance` 是否为空。如果是就报错 `A facade root has not been set.`。 
> 所以。。。如果遇到这个错误，一般都是 a. 相应的服务提供者未注册； b. 对象绑定到容器的别名跟 `static::getFacadeAccessor()` 返回不一致。
 
最后，直接把方法和参数穿透到背后的 `$instance` 去执行。