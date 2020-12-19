TaskFiber will start in multiple stages, you can hook in every stage by creating relevant files in your app directory.  


### 1. boot.php
BaseDir has ben set.
If you want to use a different ServiceContainer or ResolveContainer, now is the moment to load these.
```php
$this->service  = new MyServiceContainer($this,
	new ResolveContainer($this)
);
```

### 2. init.php
Services and Config are now setup, but no other services are instanciated yet.


### 3. ready.php
Database connections are made and stacks are initialized.


### 4. finished.php
TaskFiber api is now ready for use.