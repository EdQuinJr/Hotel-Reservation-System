# Velara Hotel Reservation System

A ServiceNow scoped application for managing hotel stays, room availability, guest reservations, and on-property activities. Velara includes a guest-facing Service Portal as well as ServiceNow modules for hotel staff.

## Features

- Browse room details and availability, then follow a guided reservation flow.
- View reservations and booking confirmation in the guest portal.
- Browse sports and leisure activities.
- Manage guest, room, reservation, activity, business-calendar, and wishlist records in ServiceNow.
- Calculate reservation duration and total payment, prevent overlapping reservations, and enforce late-cancellation rules.
- Use the included `Guest`, `Receptionist`, and `Admin` application roles.

## Application data

| Table | Purpose |
| --- | --- |
| Room | Room type, capacity, rate, status, and amenities |
| Reservation | Guest stay dates, room, status, duration, and payment totals |
| Hotel User | Guest profile and preferences, including accessibility and dietary needs |
| Sports Activity | Activity schedule, category, capacity, and rate |
| Business Calendar Day | Business-day and holiday information |
| Wishlist | Rooms saved by a guest |

The app scope is `x_1844390_d_mei_0`; the Service Portal URL suffix is `hrs_portal`.

## Install in a ServiceNow instance

This repository contains ServiceNow application metadata and XML exports. It is not a standalone web application and does not require a local build step.

1. In ServiceNow Studio, import an application from source control (or connect the existing application to source control).
2. Use this repository URL: `https://github.com/EdQuinJr/Hotel-Reservation-System`, and select the `main` branch.
3. Select the Velara application and complete the import. Your instance needs permission to create or update scoped applications and access to the repository.
4. Assign the appropriate Velara application roles to users and configure room, activity, and calendar records for your environment.
5. Open the guest portal at `https://<your-instance>.service-now.com/hrs_portal`.

Review the imported application and its access controls in a non-production instance before deploying to production. ServiceNow platform version and instance-specific setup may affect compatibility.

## Repository layout

- `2945d42fc311b2104f493eec0501317a/` — ServiceNow scoped application export.
- `sn_source_control.properties` — ServiceNow source-control path configuration.
- `LICENSE` — MIT License.

## License

Released under the MIT License. See [LICENSE](LICENSE).
