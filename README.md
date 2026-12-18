# CarFleet | Vehicle tracking and route history

CarFleet connects a vehicle's Android device to a manager's map. Select a registration number and a date to see where a vehicle travelled, then inspect individual points for their timestamps.

## Follow a location update

1. The [Android client](Car_Fleet_Management/CarFleet/android_app) collects location updates in a background service and sends them to the API.
2. The [Spring Boot API](Car_Fleet_Management/CarFleet/api) manages vehicles, users, current positions and location history in SQL Server.
3. The [React 18 dashboard](Car_Fleet_Management/CarFleet/app) uses React Leaflet to show positions and [replay a route by date](Car_Fleet_Management/CarFleet/app/src/components/Dashbaord/LocationsHistory.js).

[Read the project report](Car_Fleet_Management/CarsFleet_Report.pdf) · [Inspect the SQL schema](Car_Fleet_Management/BDD/Car_Fleet.sql)

## Local development

Use Java 17, SQL Server, Node.js with npm and Android Studio with Android SDK 33. Use an isolated test database and simulated locations. Review the SQL script before running it and use synthetic records for your test vehicle and account.

```sh
git clone https://github.com/0ZEUS01/Car_Fleet_Management.git
cd Car_Fleet_Management/Car_Fleet_Management/CarFleet/api
```

Set these variables in the API process environment. The JDBC helper reads them directly, so configuring only a Spring properties file is insufficient.

| Variable | Purpose |
| --- | --- |
| `SPRING_DATASOURCE_URL` | SQL Server JDBC URL for the Car_Fleet database |
| `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | Local database credentials |
| `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD` | SMTP credentials for email features |
| `MAIL_FROM` | Verified sender address, defaults to the SMTP username |

Run `sh mvnw spring-boot:run`. The API defaults to the loopback interface on port 8082.

In another terminal, from the cloned repository root, start the dashboard.

```sh
cd Car_Fleet_Management/CarFleet/app
npm ci
npm start
```

Open http://localhost:3000. The dashboard targets http://localhost:8082 by default. Override `REACT_APP_API_IP` in `.env.local` if needed and restart the dev server.

## Try a route

Open `Car_Fleet_Management/CarFleet/android_app` in Android Studio. The emulator uses `10.0.2.2` to reach the host. For a physical test device, set `SERVER_ADDRESS` to the host's private interface and update `static_api_ip` in `RequestSender.java` to that address and port. Use a trusted test network.

Grant location permissions on the test device, send a few simulated positions for the same vehicle, then select its plate and date in History. Check that the plotted route follows the positions in order.
