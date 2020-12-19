TaskFiber will start in multiple stages, you can hook in every stage by creating relevant files in your app directory.
After `Fiber::$basePath` and `Fiber::$appPath` is established, boot.php is loaded from `Fiber::$appPath`;
After this a ServiceContainer is instanciated