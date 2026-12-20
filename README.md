# EventHive — Database Design & SQL Queries

Relational database schema design, Entity Relationship Diagram (ERD), and PostgreSQL analytical reports for **EventHive**, an event and ticket booking platform.

## Overview

EventHive allows users to browse events, reserve multiple tickets per booking with seat-capacity validation, and cancel bookings while preserving full booking history. Monetary totals are captured at booking time so later ticket price updates do not alter historical booking records.

## ERD Links

- **Interactive ERD (diagrams.net):** [View Interactive Diagram](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=eventhive-erd.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1EEOH61bkGdIq_pTjcn0N_keUjH6pIAeK%26export%3Ddownload)
- **ERD PDF (Google Drive):** [View PDF Diagram](https://drive.google.com/drive/folders/1XEZ4jAIeq2UnakKYA8cKVzOWhg31XxVb?usp=sharing)

## Tables & Constraints

### 1. `users`
- `id`: `INTEGER GENERATED ALWAYS AS IDENTITY` (`PK`)
- `name`: `VARCHAR(150)` (`NOT NULL`)
- `email`: `VARCHAR(255)` (`NOT NULL`, `UNIQUE`)
- `password`: `TEXT` (`NOT NULL`) — hashed password
- `role`: `VARCHAR(20)` (`NOT NULL`, `DEFAULT 'attendee'`, `CHECK (role IN ('attendee', 'organizer'))`)
- `created_at`: `TIMESTAMPTZ` (`NOT NULL`, `DEFAULT NOW()`)
- `updated_at`: `TIMESTAMPTZ` (`NOT NULL`, `DEFAULT NOW()`)

### 2. `events`
- `id`: `INTEGER GENERATED ALWAYS AS IDENTITY` (`PK`)
- `title`: `VARCHAR(255)` (`NOT NULL`)
- `description`: `TEXT` (`NOT NULL`)
- `category`: `VARCHAR(100)` (`NOT NULL`)
- `date`: `TIMESTAMPTZ` (`NOT NULL`)
- `location`: `VARCHAR(255)` (`NOT NULL`)
- `total_seats`: `INTEGER` (`NOT NULL`, `CHECK (total_seats > 0)`)
- `available_seats`: `INTEGER` (`NOT NULL`, `CHECK (available_seats >= 0 AND available_seats <= total_seats)`)
- `price`: `NUMERIC(10, 2)` (`NOT NULL`, `CHECK (price >= 0)`)
- `organizer_id`: `INTEGER` (`NOT NULL`, `FK -> users(id)`)
- `created_at`: `TIMESTAMPTZ` (`NOT NULL`, `DEFAULT NOW()`)
- `updated_at`: `TIMESTAMPTZ` (`NOT NULL`, `DEFAULT NOW()`)

### 3. `bookings`
- `id`: `INTEGER GENERATED ALWAYS AS IDENTITY` (`PK`)
- `event_id`: `INTEGER` (`NOT NULL`, `FK -> events(id)`)
- `attendee_id`: `INTEGER` (`NOT NULL`, `FK -> users(id)`)
- `tickets_booked`: `INTEGER` (`NOT NULL`, `CHECK (tickets_booked > 0)`)
- `total_price`: `NUMERIC(10, 2)` (`NOT NULL`, `CHECK (total_price >= 0)`)
- `status`: `VARCHAR(20)` (`NOT NULL`, `DEFAULT 'confirmed'`, `CHECK (status IN ('confirmed', 'cancelled'))`)
- `created_at`: `TIMESTAMPTZ` (`NOT NULL`, `DEFAULT NOW()`)
- `updated_at`: `TIMESTAMPTZ` (`NOT NULL`, `DEFAULT NOW()`)

## Table Relationships

1. **User organizes events (`users` `1:N` `events` / `events` `N:1` `users`)**
   - Linked via `events.organizer_id -> users.id`.
   - An organizer can create and manage zero or more events; each event belongs to exactly one organizer.

2. **User makes bookings (`users` `1:N` `bookings` / `bookings` `N:1` `users`)**
   - Linked via `bookings.attendee_id -> users.id`.
   - A user (attendee or organizer for another user's event) can make zero or more bookings, including multiple bookings for the same event; each booking belongs to one user.

3. **Event receives bookings (`events` `1:N` `bookings` / `bookings` `N:1` `events`)**
   - Linked via `bookings.event_id -> events.id`.
   - An event can receive zero or more bookings; each booking references one event.

4. **Many-to-Many (`M:N`) Attendance via `bookings`**
   - A user can attend many events, and an event can have many attendees. This `M:N` attendance relationship is modeled through the `bookings` junction table using the `User makes bookings` (`1:N`) and `Event receives bookings` (`1:N`) relationships, separate from the `User organizes events` relationship.

## SQL Queries (`queries.sql`)

1. **Query 1 — Booking history:** Joins `bookings`, `users`, and `events` (`INNER JOIN`) to return all bookings (including `cancelled`), ordered by `booking_id` ascending.
2. **Query 2 — Events with no booking history:** Uses `NOT EXISTS` to list events that have never received any booking record, ordered by `event_id` ascending.
3. **Query 3 — Available tech events:** Filters `tech` events with `available_seats > 0` starting on or after `2027-02-01 09:00:00+06`, ordered by event `date` and `event_id` ascending.
4. **Query 4 — Ticket sales and revenue:** Filters `confirmed` bookings with `WHERE`, groups by `e.id, e.title`, restricts to events with `COUNT(b.id) > 2` via `HAVING`, and orders by `revenue DESC, e.id ASC`.
