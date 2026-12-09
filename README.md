# Lavarel blog project

#### 1. Clone project from github
```
git clone https://github.com/hristosponos/mm24blog.git
cd mm24blog
```

#### 2. Install required software
on mac:
```
brew install php composer
curl -fsSL https://bun.sh/install | bash
```
Windows:
```
winget install -i PHP.PHP.8.5 Microsoft.VisualStudioCode Git.Git 
powershell -c "irm bun.sh/install.ps1|iex"
```

#### 3. Enabling extensions
1. To locate php.ini file on your device: ```php --ini```
2. Open the file
3. Remove ```;```from following lines or just paste somewhere
```
extension=curl
extension=fileinfo
extension=mbstring
extension=openssl
extension=pdo_sqlite
extension=sqlite3
extension=zip
```
4. ```php -m``` to see whats enabled

#### 4. Installing deps
```composer install``` for PHP packeages.
```bun install``` for JS packages.

#### 5. Installing deps
Copy contents of .env.example file to .env, then ```php artisan key:generate```

#### 6. Database migration
Run `php artisan migrate`, answer yes when asked to create SQLite file.
Run `php artisan storage:link` for uploaded post images.

#### 7. Running the server locally
```
composer run dev
```
Open [localhost:8000](http://localhost:8000/)
