# Installation

## Requirements
Before installing **Akismet for PHP**, you need to make sure you have [PHP](https://www.php.net)
and [Composer](https://getcomposer.org), the PHP package manager, up and running.
	
You can verify if you're already good to go with the following commands:

```powershell
php --version
# PHP 8.6.1 (cli) (built: Dec 15 2026 21:34:17) (NTS Visual C++ 2026 x64)

composer --version
# Composer version 2.11.4 2026-12-09 16:36:26
```

## Installing with Composer package manager

### 1. Install it
From a command prompt, run:

```powershell
composer require cedx/akismet
```

### 2. Import it
Now in your [PHP](https://www.php.net) code, you can use:

```php
use Belin\Akismet\{
  Author,
  Blog,
  CheckResult,
  Client,
  Comment
};
```
