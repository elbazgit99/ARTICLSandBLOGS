# PHP Full-Stack Project Architecture

## 1. Introduction

A well-organized project structure helps developers maintain, understand, and scale applications.

This architecture uses **MVC (Model-View-Controller)** and separates responsibilities such as:

- CRUD operations
- Form validation
- Authentication
- Authorization
- Session and file storage
- Controllers
- Models
- Views
- Public assets

The objective is to create a reusable structure suitable for small and medium PHP projects that can grow as the application becomes more complex.

---

## 2. Recommended Project Structure

```text
my-project/
│
├── app/
│   │
│   ├── Controllers/
│   │   ├── DeviceController.php
│   │   ├── UserController.php
│   │   └── AuthController.php
│   │
│   ├── Models/
│   │   ├── Device.php
│   │   ├── User.php
│   │   └── Location.php
│   │
│   ├── Views/
│   │   ├── layouts/
│   │   │   ├── header.php
│   │   │   └── footer.php
│   │   │
│   │   ├── devices/
│   │   │   ├── index.php
│   │   │   ├── create.php
│   │   │   ├── edit.php
│   │   │   └── show.php
│   │   │
│   │   ├── auth/
│   │   │   ├── login.php
│   │   │   └── register.php
│   │   │
│   │   └── errors/
│   │       ├── 403.php
│   │       ├── 404.php
│   │       └── 500.php
│   │
│   ├── Validators/
│   │   ├── DeviceValidator.php
│   │   └── UserValidator.php
│   │
│   ├── Services/
│   │   ├── AuthService.php
│   │   └── DeviceService.php
│   │
│   ├── Middleware/
│   │   ├── AuthMiddleware.php
│   │   └── RoleMiddleware.php
│   │
│   └── Helpers/
│       ├── session.php
│       ├── flash.php
│       └── response.php
│
├── config/
│   ├── database.php
│   └── app.php
│
├── routes/
│   └── web.php
│
├── storage/
│   ├── sessions/
│   ├── logs/
│   └── uploads/
│
├── public/
│   ├── index.php
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   └── .htaccess
│
├── database/
│   ├── migrations/
│   └── seeders/
│
├── tests/
│   ├── Unit/
│   └── Feature/
│
├── vendor/
│
├── .env
├── .gitignore
└── composer.json
```

---

## 3. Folder Responsibilities

### 3.1. app/

The `app/` directory contains the main application logic.

It includes controllers, models, views, validators, services, middleware, and helpers.

### 3.2. Controllers/

**Responsibility:** Handle incoming requests and coordinate application operations.

Examples:

- `DeviceController.php`
- `UserController.php`
- `AuthController.php`

A controller receives a request, calls the appropriate service or model, and decides which response or view to return.

Controllers should not contain large SQL queries or HTML templates.

### 3.3. Models/

**Responsibility:** Handle database operations and represent application data.

Models contain CRUD operations:

- Create records.
- Read records.
- Update records.
- Delete records.

Example: `Device.php`

```php
function getAllDevices($conn) {
    $sql = "SELECT * FROM devices";
    $result = mysqli_query($conn, $sql);

    return mysqli_fetch_all($result, MYSQLI_ASSOC);
}
```

Database queries should be organized here rather than scattered throughout controllers and views.

### 3.4. Views/

**Responsibility:** Display information to users.

Views contain HTML and PHP output.

Examples:

- `devices/index.php`
- `devices/create.php`
- `devices/edit.php`
- `auth/login.php`

Views should display data provided by controllers rather than directly performing database operations.

### 3.5. Validators/

**Responsibility:** Validate submitted data before processing it.

Examples:

- Required fields.
- Valid email format.
- Password length.
- Allowed device statuses.
- Valid serial number format.

Example: `DeviceValidator.php`

```php
function isValidStatus($status) {
    $allowedStatuses = [
        'online',
        'offline',
        'under maintenance'
    ];

    return in_array($status, $allowedStatuses, true);
}
```

Keep reusable validation rules separate from database operations.

**Note:** Validation requiring database access, such as checking whether a serial number already exists, can be handled by a service or model.

### 3.6. Services/

**Responsibility:** Handle business logic and coordinate multiple components.

Examples:

- `AuthService.php`
- `DeviceService.php`

An authentication service might:

1. Retrieve a user.
2. Verify their password.
3. Establish their session.
4. Return a login result.

Services are useful when an operation requires more than a simple database query.

### 3.7. Middleware/

**Responsibility:** Check whether a request is allowed to continue.

Examples:

- Check whether a user is logged in.
- Check whether a user has an administrator role.
- Check whether a user is allowed to delete a device.

Middleware is commonly used for authentication and authorization checks before a controller action executes.

### 3.8. Helpers/

**Responsibility:** Provide reusable utility functions.

Examples:

- `session.php`: Start and manage PHP sessions.
- `flash.php`: Set and retrieve flash messages.
- `response.php`: Handle common response operations.

Helpers should contain reusable functions that do not belong exclusively to one model or controller.

---

## 4. Configuration and Storage

### 4.1. config/

Contains application configuration.

Examples:

- `database.php`: Database connection.
- `app.php`: General application settings.

Sensitive credentials should be stored in environment variables rather than committed directly to source control.

### 4.2. storage/

Contains files generated or managed by the application.

```text
storage/
├── sessions/
├── logs/
└── uploads/
```

| Folder | Responsibility |
|---|---|
| sessions/ | PHP session files, when using file-based sessions |
| logs/ | Application logs and error logs |
| uploads/ | Uploaded files |

**Important distinction:**

- PHP sessions are server-side storage.
- JavaScript `localStorage` is browser-side storage.
- JavaScript `localStorage` logic belongs in `public/assets/js/`.
- The `storage/` directory is not where browser localStorage data is saved.

### 4.3. routes/

Contains application routes.

Example: `web.php`

Routes map URLs and HTTP methods to controller actions.

Examples:

- `GET /devices` → Display devices.
- `GET /devices/create` → Display the creation form.
- `POST /devices` → Create a device.
- `GET /devices/edit` → Display an update form.
- `POST /devices/delete` → Delete a device.

---

## 5. Authentication vs Authorization

These concepts are related but have different responsibilities.

### Authentication

**Question: Who are you?**

Authentication verifies the identity of a user.

Examples:

- Login.
- Logout.
- Password verification.
- Session creation.
- Registration.

Recommended location: `Services/AuthService.php`, with request handling in `Controllers/AuthController.php`.

Use PHP's:

- `password_hash()`
- `password_verify()`

Never store passwords as plain text.

### Authorization

**Question: What are you allowed to do?**

Authorization determines which actions a user can perform.

Examples:

- Administrators can delete devices.
- Regular users can only view devices.
- Managers can update records.
- Guests cannot access protected pages.

Recommended location: `Middleware/`.

**Remember:**

Authentication = Identity verification.

Authorization = Permission verification.

---

## 6. MVC Architecture

MVC stands for:

| Component | Responsibility |
|---|---|
| Model | Data and database operations |
| View | User interface and presentation |
| Controller | Handles requests and coordinates operations |

### How MVC works

1. The browser sends an HTTP request.
2. The router identifies the requested route.
3. Middleware checks authentication and authorization when required.
4. The controller receives the request.
5. The controller coordinates validation, services, and models.
6. The model interacts with the database when needed.
7. The controller passes data to the appropriate view.
8. The view generates the HTML response.
9. The browser displays the response.

### Request flow diagram

```text
             Browser
                |
                v
         Public / Router
                |
                v
            Middleware
                |
                v
           Controller
                |
                v
       Validator / Service
                |
                v
              Model
                |
                v
            Database
                |
                v
           Controller
                |
                v
              View
                |
                v
         HTML Response
                |
                v
             Browser
```

The flow can vary depending on the type of request. For example, a request that only displays a page may not require validation or a database write.

---

## 7. Public Directory

The `public/` directory is the application's web-accessible entry point.

It contains:

```text
public/
├── index.php
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
└── .htaccess
```

Responsibilities:

- `index.php`: Main application entry point.
- `assets/css/`: CSS files.
- `assets/js/`: JavaScript files.
- `assets/images/`: Public images.
- `.htaccess`: Apache URL rewriting and server configuration.

**Security recommendation:** Only the `public/` directory should be exposed as the web server document root.

Keep `app/`, `config/`, `storage/`, `.env`, and other internal files outside the public web root.

---

## 8. Database and Testing

### database/

Contains database-related development resources.

- `migrations/`: Database structure changes.
- `seeders/`: Initial or sample data.

### tests/

Contains automated tests.

- `Unit/`: Tests individual functions and components.
- `Feature/`: Tests complete application features and workflows.

### vendor/

Contains third-party dependencies installed through Composer.

Do not manually edit files inside this directory.

### composer.json

Defines PHP dependencies and autoloading configuration.

### .env

Stores environment-specific configuration, such as database credentials.

Do not commit real credentials to Git.

### .gitignore

Defines files and directories Git should ignore.

Example:

```gitignore
/vendor/
/.env
/storage/logs/
/storage/sessions/
```

---

## 9. Mapping the 10 Requirements to the Project Structure

| Requirement | Location |
|---|---|
| 1. CRUD functions | `app/Models/` |
| 2. MVC architecture | `app/` |
| 3. Form validators | `app/Validators/` |
| 4. Session and local storage | `app/Helpers/`, `storage/`, `public/assets/js/` |
| 5. Authentication | `app/Services/`, `app/Controllers/` |
| 6. Authorization | `app/Middleware/` |
| 7. Controllers | `app/Controllers/` |
| 8. Models | `app/Models/` |
| 9. Views | `app/Views/` |
| 10. Public resources | `public/` |

---

## 10. Professional Development Recommendations

1. **Separate responsibilities:** Each folder should have a clear purpose.
2. **Keep SQL queries in models:** Avoid scattering database queries throughout the application.
3. **Keep controllers focused:** Controllers should coordinate operations, not contain the entire application.
4. **Separate authentication from authorization:** Identity and permissions are different concerns.
5. **Validate on the server:** JavaScript validation alone is not sufficient.
6. **Use prepared statements:** Protect database queries against SQL injection.
7. **Protect sensitive files:** Keep configuration and environment files outside the public directory.
8. **Hash passwords:** Use `password_hash()` and `password_verify()`.
9. **Use reusable functions:** Avoid repeating the same logic across different pages.
10. **Test your application:** Test individual functions and complete user workflows.

---

## 11. Final Recommendation

This structure is a recommended architecture, not a requirement to create every folder in every project.

For a small PHP CRUD application, start with:

- Controllers
- Models
- Views
- Validators
- Config
- Public

Introduce Services, Middleware, Storage, Tests, and other layers when the application needs them.

**Recommended learning progression:**

1. Understand CRUD operations using procedural PHP and MySQLi.
2. Separate database queries from HTML.
3. Learn form validation and reusable functions.
4. Understand sessions and flash messages.
5. Implement authentication.
6. Implement authorization.
7. Learn MVC and the responsibilities of each layer.
8. Introduce routing and middleware.
9. Learn object-oriented PHP.
10. Explore a framework such as Laravel.

The most important principle is to understand why each component exists before introducing more complexity into your application.
