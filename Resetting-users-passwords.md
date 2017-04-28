With [tinker](https://github.com/laravel/tinker), one can:

```
use Cartalyst\Sentinel\Native\Facades\Sentinel;
use Cartalyst\Sentinel\Hashing\NativeHasher;
use SLBR\Models\User;

$u = User::find(10004);
$hasher = new NativeHasher();
$p = $hasher->hash("whatevernewpasswordvalueis");
```