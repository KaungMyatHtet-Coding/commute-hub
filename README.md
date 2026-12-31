# CommuteHub

CommuteHub coordinates shared journeys in Yangon. Verified drivers can offer seats and define ordered stops. Riders can filter journeys, request a forward segment and track booking status.

## Architecture

Laravel 11 handles verification, rides and bookings. Inertia, React 18 and TypeScript provide the web interface. The booking layer checks segment order and seat availability and updates booking and ride state as a request is handled.

## Run locally

Use PHP 8.2 or newer with PDO SQLite, Composer and Node.js. From a clean checkout in PowerShell:

```powershell
composer install
npm ci
Copy-Item .env.example .env
php artisan key:generate
New-Item -ItemType File database/database.sqlite -ErrorAction Stop
php artisan migrate
npm run build
php artisan serve --host=127.0.0.1
```

Open http://127.0.0.1:8000. Use fictional profiles and vehicle details. Driver publishing requires verification and an active vehicle. Keep identity files out of the demo and review historical admin defaults before operating any reachable instance.

[Official portfolio](https://kaungmyathtet.tech/)
