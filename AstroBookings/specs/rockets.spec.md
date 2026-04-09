# Rocket Management API Specification

## Problem Description
- As an administrator, I want to **add new rockets to the system** so that they can be offered for space travel bookings.
- As a user, I want to **view the list of available rockets** so that I can select one for my trip.
- As an administrator, I want to **update rocket details** so that information remains accurate and up-to-date.

## Solution Overview
- Implement a simple REST API with endpoints to create, read, and update rocket information, allowing administrators to manage the rocket inventory and users to browse available options.

## Acceptance Criteria
- [ ] When an administrator submits valid rocket data (name, range, capacity), the system shall create a new rocket entry.
- [ ] If the rocket name already exists, the system shall reject the creation request with an error message.
- [ ] When a user requests the list of rockets, the system shall return all available rockets with their details.
- [ ] If no rockets are available, the system shall return an empty list.
- [ ] When an administrator updates a rocket with valid data, the system shall modify the existing rocket entry.
- [ ] If the rocket to update does not exist, the system shall return a not found error.
- [ ] The system shall validate that capacity is between 1 and 10 passengers.
- [ ] The system shall validate that range is one of: "suborbital", "orbital", "moon", "mars".
- [ ] While processing requests, the system shall ensure data integrity and handle concurrent updates appropriately.