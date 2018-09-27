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
