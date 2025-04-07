# UI and Backend Refactor - Phase 4

## Changes

### UI Structure
- **Introduced SidebarUtil** to centralize sidebar population and navigation logic across most controllers.
- **Introduced WindowConfig** to define and apply consistent default, minimum, and maximum window dimensions.
- **Removed AppointmentController.java** and **AppointmentView.fxml**.
- **Added SalesRepBookingController.java** and **SalesRepBookingView.fxml** for a new SalesRep-focused booking process.
- **Added Mechanic.java model**, **MechanicDAO.java**, and **MechanicService.java**.
- **Refactored MechanicDashboardController** to display a table of appointments instead of just statistics. Note: This controller implements its own sidebar logic instead of using SidebarUtil.

### Data Handling & Display
- **Modified AppointmentHistoryController** and **AuditLogController** to fetch data from database views (`VW_APPOINTMENT_HISTORY`, `VW_AUDIT_LOG`) using `@NamedNativeQuery`.
- **Added columns to AppointmentHistoryView** (Vehicle Make/Model, Service/Package/Mechanic Names) and **AuditLogView** (User Name) based on data from views.
- **Modified AppointmentService** to use the view for `getAllAppointments` and a stored procedure (`INSERT_APPOINTMENT`) for scheduling, now including timeslot. Removed old insert/delete methods.
- **Modified AuditLogService**, **ServicePackageService**, **ServiceService** to use named queries or HQL for data retrieval.
- **Standardized model classes** (Customer, Vehicle, Service, ServicePackage, User) with default constructors, standard getters/setters, and `toString()` methods for UI controls.

### Authentication & Context
- **Modified LoginController** to store `loggedInUserId` instead of username.
- **Added logic in LoginController** to call a database procedure (`VEHICLE_MAINTENANCE_PKG.SET_USER_ID`) to set user context after successful login.
- **Added user 'Active' status check during login**.

### Configuration
- **Added IntelliJ database connection configuration** (`.idea/dataSources.xml`).
- **Added Mechanic mapping to `hibernate.cfg.xml`**.
- **Updated `module-info.java` to export new packages**.

## Impact

### Behavioral Changes
- Sidebar navigation is now mostly consistent across different views.
- Application windows have standardized default and min/max sizes.
- The method for booking/managing appointments has changed; the old view is gone, replaced by a SalesRep-specific booking interface. How Admins/Mechanics manage appointments is not fully covered by this diff.
- Login now sets a database context, which might be used by triggers or procedures for auditing/authorization. User status is now checked.
- AppointmentHistory and AuditLog tables display more descriptive information (names instead of just IDs).
- MechanicDashboard now actively displays appointment data relevant to the logged-in mechanic.

### Dependencies Affected
- Requires new database objects: `VW_APPOINTMENT_HISTORY`, `VW_AUDIT_LOG`, `VEHICLE_MAINTENANCE_PKG.SET_USER_ID`, `INSERT_APPOINTMENT`.
- Code previously navigating to or interacting with `AppointmentView/Controller` will be broken.
- Code relying on `LoginController.getLoggedInUser()` returning a username (it now returns `userId`) may be broken.

### Breaking Changes
- Removal of `AppointmentController/View`.
- Change in return value type/meaning of `LoginController.getLoggedInUser()`.

### Performance Implications
- Data fetching for history/logs now relies on database view performance.
- Appointment scheduling relies on stored procedure performance.