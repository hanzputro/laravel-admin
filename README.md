# Laravel Setup
- Open your PowerShell, Run as administrator...
    - use this code `Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.4'))`
- install laravel via composer:
    - install laravel `composer global require laravel/installer`
    - create project `laravel new laravel-admin` => none => mysql => default database migrations:yes => npm and npm run build:yes
    - serve the project `php artisan serve`
- install breeze:
    - open the project, `cd laravel-admin`
    - install laravel/breeze in the composer `composer require laravel/breeze --dev`
    - add packages for blade template `php artisan breeze:install` => blade => dark mode:yes => PHPUnit:1
- run the laravel project `composer run dev`

# Add into Github
- `git init`
- `git remote add origin git@github.com:hanzputro/laravel-admin.git`
- `git fetch origin`
- `git checkout -b master`
- `git add .`
- `git commit -m 'setup'`
- `git push --set-upstream origin master`

# Add Json Web Token (JWT)
- install laravel/sanctum for enabling the API, adding API Routes `php artisan install:api`