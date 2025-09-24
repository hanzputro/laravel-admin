"# laravel-admin" 

# Laravel Setup
- Open your PowerShell, Run as administrator...
    - use this code `Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.4'))`
- install laravel via composer:
    - install laravel `composer global require laravel/installer`
    - create project `laravel new laravel-admin` => livewire => laravel => Laravel Volt:no => Testing => Pest => npm and npm run build:yes
- open the project, `cd laravel-admin` then `composer run dev`

# add into Github
- `git init`
- `git remote add origin git@github.com:hanzputro/laravel-admin.git`
- `git fetch origin`
- `git checkout -b main`
- `git add .`
- `git commit -m 'setup'`
- `git push --set-upstream origin main`