
**Folder Structure:**

```
radius-booking/
├── radius-booking.php
├── includes/
│   ├── Api/
│   │   ├── Contracts/
│   │   │   └── RouteRegistrarInterface.php
│   │   ├── Routes/
│   │   │   ├── BaseRouteRegistrar.php
│   │   │   ├── AppointmentRoute.php
│   │   │   ├── CustomerRoute.php
│   │   │   └── EmployeeRoute.php
│   │   ├── Controllers/
│   │   │   ├── BaseController.php
│   │   │   ├── AppointmentController.php
│   │   │   ├── CustomerController.php
│   │   │   └── EmployeeController.php
│   │   ├── ApiRegistrar.php
│   │   ├── Helpers/
│   │   │   ├── RequestHelper.php
│   │   │   └── ResponseHelper.php
```

**Code Files:**

**1. `radius-booking/radius-booking.php` (Main Plugin File)**

```php
add_action('rest_api_init', function () {
    $apiRegistrar = new ApiRegistrar();
    $apiRegistrar->register_all_routes();
});
```
*   **`add_action('rest_api_init', ...)`:** This hooks into the `rest_api_init` action, which is triggered when the REST API is initialized.
*   **`ApiRegistrar::register_all_routes()`:** This method is called to register all the API routes.

**2. `radius-booking/includes/Api/Contracts/RouteRegistrarInterface.php` (Interface)**

```php
<?php

namespace RadiusBooking\Api\Contracts;

interface RouteRegistrarInterface {
    public function register_routes(): void;
}
```

*   **Purpose:**  This interface defines the `register_routes()` method, which all route registrar classes must implement.  This ensures consistency and allows for polymorphism.
*   **`RouteRegistrarInterface`:**  The name of the interface.
*   **`register_routes()`:**  The method that must be implemented to register the API routes.

**3. `radius-booking/includes/Api/Routes/BaseRouteRegistrar.php` (Abstract Class)**

```php
<?php

namespace RadiusBooking\Api\Routes;

use RadiusBooking\Api\Contracts\RouteRegistrarInterface;
use RadiusBooking\Api\Controllers\BaseController;

abstract class BaseRouteRegistrar implements RouteRegistrarInterface {

    protected string $namespace = 'radius-booking/v1'; // API namespace
    protected string $rest_base; // Base URL for the resource (e.g., 'appointments')
    protected BaseController $controller; // Controller instance

    public function __construct() {
        $this->controller = $this->get_controller();
    }

    abstract protected function get_controller(): BaseController; // Abstract method to get the controller instance

    protected function get_collection_methods(): array {
        return [
            [
                'methods'             => 'GET',
                'callback'            => [ $this->controller, 'get_items' ],
                'permission_callback' => [ $this->controller, 'permission_check' ],
            ],
            [
                'methods'             => 'POST',
                'callback'            => [ $this->controller, 'create_item' ],
                'permission_callback' => [ $this->controller, 'permission_check' ],
                'args'                => [], // Add validation args if needed
            ],
        ];
    }

    protected function get_single_item_methods(): array {
        return [
            [
                'methods'             => 'GET',
                'callback'            => [ $this->controller, 'get_item' ],
                'permission_callback' => [ $this->controller, 'permission_check' ],
                'args'                => [
                    'id' => [
                        'validate_callback' => fn( $param ) => is_numeric( $param ),
                    ],
                ],
            ],
            [
                'methods'             => [ 'PUT', 'PATCH' ],
                'callback'            => [ $this->controller, 'update_item' ],
                'permission_callback' => [ $this->controller, 'permission_check' ],
                'args'                => [], // Add validation args if needed
            ],
            [
                'methods'             => 'DELETE',
                'callback'            => [ $this->controller, 'delete_item' ],
                'permission_callback' => [ $this->controller, 'permission_check' ],
                'args'                => [
                    'id' => [
                        'required'          => true,
                        'validate_callback' => fn( $param ) => is_numeric( $param ),
                    ],
                ],
            ],
        ];
    }

    public function register_routes(): void {
        // Register default CRUD routes (Collection)
        register_rest_route(
            $this->namespace,
            '/' . $this->rest_base,
            $this->get_collection_methods()
        );

        // Register default CRUD routes (Single Item)
        register_rest_route(
            $this->namespace,
            '/' . $this->rest_base . '/(?P<id>\d+)',
            $this->get_single_item_methods()
        );

        // Register any custom routes defined by child classes
        if ( method_exists( $this, 'register_custom_routes' ) ) {
            $this->register_custom_routes();
        }
    }
}
```

*   **Purpose:**  This abstract class provides a base implementation for route registrars.  It registers the standard CRUD routes (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) for a resource.  It also allows child classes to register custom routes.
*   **`$namespace`:**  The namespace for the API routes.  This is used to group the routes together.
*   **`$rest_base`:**  The base URL for the resource (e.g., 'appointments', 'customers').
*   **`$controller`:**  The controller instance that will handle the API requests.
*   **`get_controller()`:**  An abstract method that must be implemented by child classes to return the controller instance.
*   **`get_collection_methods()`:**  Returns an array of methods for the collection endpoint (e.g., `GET` for getting a list of items, `POST` for creating a new item).
*   **`get_single_item_methods()`:**  Returns an array of methods for the single item endpoint (e.g., `GET` for getting a specific item, `PUT` or `PATCH` for updating an item, `DELETE` for deleting an item).
*   **`register_routes()`:**  The main method that registers the API routes.  It registers the standard CRUD routes and then calls the `register_custom_routes()` method (if it exists) to register any custom routes.
*   **`register_custom_routes()`:** This function checks if it exits and call it for register custom route.

**4. `radius-booking/includes/Api/Controllers/BaseController.php` (Abstract Class)**

```php
<?php

namespace RadiusBooking\Api\Controllers;

use WP_REST_Controller;
use WP_REST_Response;
use WP_REST_Request;

abstract class BaseController extends WP_REST_Controller {

    protected string $namespace = 'radius-booking/v1';
    protected string $rest_base;

    // Permission check for all routes (override if needed)
    public function permission_check( WP_REST_Request $request ): bool {
        // You can add capability checks or authentication here
        return current_user_can( 'edit_posts' ); // Check if user has 'edit_posts' capability
    }

    // Collection: GET /rest_base
    public function get_items( WP_REST_Request $request ): WP_REST_Response {
        return new WP_REST_Response( [ 'message' => "List of {$this->rest_base}" ], 200 );
    }

    // Collection: POST /rest_base
    public function create_item( WP_REST_Request $request ): WP_REST_Response {
        return new WP_REST_Response( [ 'message' => "Create new {$this->rest_base}" ], 201 );
    }

    // Single item: GET /rest_base/{id}
    public function get_item( WP_REST_Request $request ): WP_REST_Response {
        $id = (int) $request->get_param( 'id' );
        return new WP_REST_Response( [ 'message' => "Get {$this->rest_base} with ID $id" ], 200 );
    }

    // Single item: PUT/PATCH /rest_base/{id}
    public function update_item( WP_REST_Request $request ): WP_REST_Response {
        $id = (int) $request->get_param( 'id' );
        return new WP_REST_Response( [ 'message' => "Update {$this->rest_base} with ID $id" ], 200 );
    }

    // Single item: DELETE /rest_base/{id}
    public function delete_item( WP_REST_Request $request ): WP_REST_Response {
        $id = (int) $request->get_param( 'id' );
        return new WP_REST_Response( [ 'message' => "Delete {$this->rest_base} with ID $id" ], 200 );
    }
}
```

*   **Purpose:**  This abstract class provides a base implementation for controllers. It handles basic CRUD operations and permission checks.  Child classes extend this class to implement the specific logic for each resource.
*   **`$namespace`:**  The API namespace.
*   **`$rest_base`:**  The base URL for the resource.
*   **`permission_check()`:**  A method that checks if the user has permission to access the API.  By default, it checks if the user has the `edit_posts` capability.
*   **`get_items()`:**  Handles the `GET` request for the collection endpoint (e.g., `/appointments`).
*   **`create_item()`:**  Handles the `POST` request for the collection endpoint (e.g., `/appointments`).
*   **`get_item()`:**  Handles the `GET` request for the single item endpoint (e.g., `/appointments/123`).
*   **`update_item()`:**  Handles the `PUT` or `PATCH` request for the single item endpoint (e.g., `/appointments/123`).
*   **`delete_item()`:**  Handles the `DELETE` request for the single item endpoint (e.g., `/appointments/123`).

**5. `radius-booking/includes/Api/Controllers/AppointmentController.php` (Controller)**

```php
<?php

namespace RadiusBooking\Api\Controllers;

use WP_REST_Response;
use WP_REST_Request;

class AppointmentController extends BaseController {

    protected string $rest_base = 'appointments';

    // Override methods to implement real logic
    public function get_items( $request ): WP_REST_Response {
        // Your logic to fetch appointment list here
        return new WP_REST_Response( [ 'appointments' => [] ], 200 );
    }

    public function create_item( $request ): WP_REST_Response {
        // Your logic to create appointment here
        return new WP_REST_Response( [ 'created' => true ], 201 );
    }

    public function get_upcoming_appointments(WP_REST_Request $request): WP_REST_Response {
        // Your logic to fetch upcoming appointments
        return new WP_REST_Response(['upcoming_appointments' => []], 200);
    }

    // Similarly override other CRUD methods
}
```

*   **Purpose:**  This class extends `BaseController` and implements the specific logic for managing appointments.
*   **`$rest_base`:**  Set to 'appointments', indicating the base URL for this resource.
*   **`get_items()`, `create_item()`, `get_upcoming_appointments()`:**  These methods are overridden to provide the specific logic for handling appointment-related requests. *Replace the placeholder comments with your actual implementation.*

**6. `radius-booking/includes/Api/Controllers/CustomerController.php` (Controller)**

```php
<?php

namespace RadiusBooking\Api\Controllers;

use WP_REST_Response;

class CustomerController extends BaseController {

    protected string $rest_base = 'customers';

    public function get_items( $request ): WP_REST_Response {
        // Your logic to fetch customer list here
        return new WP_REST_Response( [ 'customers' => [] ], 200 );
    }

    public function create_item( $request ): WP_REST_Response {
        // Your logic to create customer here
        return new WP_REST_Response( [ 'created' => true ], 201 );
    }
}
```

*   **Purpose:** This class extends `BaseController` and implements the specific logic for managing customers.
*   **`$rest_base`:** Set to 'customers', indicating the base URL for this resource.
*   **`get_items()`, `create_item()`:** These methods are overridden to provide the specific logic for handling customer-related requests. *Replace the placeholder comments with your actual implementation.*

**7. `radius-booking/includes/Api/Controllers/EmployeeController.php` (Controller)**

```php
<?php

namespace RadiusBooking\Api\Controllers;

use WP_REST_Response;

class EmployeeController extends BaseController {

    protected string $rest_base = 'employees';

    public function get_items( $request ): WP_REST_Response {
        // Your logic to fetch employee list here
        return new WP_REST_Response( [ 'employees' => [] ], 200 );
    }

    public function create_item( $request ): WP_REST_Response {
        // Your logic to create employee here
        return new WP_REST_Response( [ 'created' => true ], 201 );
    }
}
```

*   **Purpose:** This class extends `BaseController` and implements the specific logic for managing employees.
*   **`$rest_base`:** Set to 'employees', indicating the base URL for this resource.
*   **`get_items()`, `create_item()`:** These methods are overridden to provide the specific logic for handling employee-related requests. *Replace the placeholder comments with your actual implementation.*

**8. `radius-booking/includes/Api/Routes/AppointmentRoute.php` (Route Registrar)**

```php
<?php

namespace RadiusBooking\Api\Routes;

use RadiusBooking\Api\Controllers\AppointmentController;

class AppointmentRoute extends BaseRouteRegistrar {

    protected string $rest_base = 'appointments';

    protected function get_controller(): AppointmentController {
        return new AppointmentController();
    }

    public function register_custom_routes(): void {
        register_rest_route(
            $this->namespace,
            '/' . $this->rest_base . '/upcoming',
            [
                [
                    'methods'             => 'GET',
                    'callback'            => [ $this->controller, 'get_upcoming_appointments' ],
                    'permission_callback' => [ $this->controller, 'permission_check' ],
                ],
            ]
        );
    }
}
```

*   **Purpose:** This class extends `BaseRouteRegistrar` and registers the routes for the appointments resource. It also defines a custom route `/appointments/upcoming` to retrieve upcoming appointments.
*   **`$rest_base`:** Set to 'appointments'.
*   **`get_controller()`:** Returns an instance of `AppointmentController`.
*   **`register_custom_routes()`:** Registers the custom route `/appointments/upcoming` and associates it with the `get_upcoming_appointments()` method in the `AppointmentController`.

**9. `radius-booking/includes/Api/Routes/CustomerRoute.php` (Route Registrar)**

```php
<?php

namespace RadiusBooking\Api\Routes;

use RadiusBooking\Api\Controllers\CustomerController;

class CustomerRoute extends BaseRouteRegistrar {

    protected string $rest_base = 'customers';

    protected function get_controller(): CustomerController {
        return new CustomerController();
    }
}
```

*   **Purpose:** This class extends `BaseRouteRegistrar` and registers the routes for the customers resource.
*   **`$rest_base`:** Set to 'customers'.
*   **`get_controller()`:** Returns an instance of `CustomerController`.

**10. `radius-booking/includes/Api/Routes/EmployeeRoute.php` (Route Registrar)**

```php
<?php

namespace RadiusBooking\Api\Routes;

use RadiusBooking\Api\Controllers\EmployeeController;

class EmployeeRoute extends BaseRouteRegistrar {

    protected string $rest_base = 'employees';

    protected function get_controller(): EmployeeController {
        return new EmployeeController();
    }
}
```

*   **Purpose:** This class extends `BaseRouteRegistrar` and registers the routes for the employees resource.
*   **`$rest_base`:** Set to 'employees'.
*   **`get_controller()`:** Returns an instance of `EmployeeController`.

**11. `radius-booking/includes/Api/ApiRegistrar.php` (API Registrar)**

```php
<?php

namespace RadiusBooking\Api;

use RadiusBooking\Api\Routes\AppointmentRoute;
use RadiusBooking\Api\Routes\CustomerRoute;
use RadiusBooking\Api\Routes\EmployeeRoute;

class ApiRegistrar {

    protected array $routeRegistrars = [
        AppointmentRoute::class,
        CustomerRoute::class,
        EmployeeRoute::class,
        // Add new Route classes here
    ];

    public function register_all_routes(): void {
        foreach ( $this->routeRegistrars as $registrarClass ) {
            $registrar = new $registrarClass();
            $registrar->register_routes();
        }
    }
}
```

*   **Purpose:** This class is responsible for loading and registering all the route registrars.
*   **`$routeRegistrars`:** An array of route registrar classes.  Add your new route registrars here.
*   **`register_all_routes()`:** This method iterates through the `$routeRegistrars` array, instantiates each class, and calls its `register_routes()` method.

**12. `radius-booking/includes/Api/Helpers/RequestHelper.php` (Helper Class)**

```php
<?php

namespace RadiusBooking\Api\Helpers;

use WP_REST_Request;

class RequestHelper {
    public static function get_param( WP_REST_Request $request, string $key, $default = null ) {
        return $request->get_param( $key ) ?? $default;
    }
}
```

*   **Purpose:** This helper class provides utility functions for working with `WP_REST_Request` objects.
*   **`get_param()`:** A static method that retrieves a parameter from the request.

**13. `radius-booking/includes/Api/Helpers/ResponseHelper.php` (Helper Class)**

```php
<?php

namespace RadiusBooking\Api\Helpers;

use WP_REST_Response;

class ResponseHelper {
    public static function success( $data, int $status = 200 ): WP_REST_Response {
        return new WP_REST_Response( $data, $status );
    }

    public static function error( $message, int $status = 400 ): WP_REST_Response {
        return new WP_REST_Response( [ 'error' => $message ], $status );
    }
}
```

*   **Purpose:** This helper class provides utility functions for creating `WP_REST_Response` objects.
*   **`success()`:** A static method that creates a success response with the specified data and status code.
*   **`error()`:** A static method that creates an error response with the specified message and status code.

**Installation Instructions:**

1.  **Create the Plugin Directory:** Create a directory named `radius-booking` in your WordPress `wp-content/plugins/` directory.
2.  **Create the Folder Structure:** Create the folder structure inside the `radius-booking` directory as described above.
3.  **Copy the Code Files:** Copy the code from each file into its corresponding file in the folder structure.
4.  **Activate the Plugin:** In your WordPress admin panel, go to the "Plugins" section and activate the "Radius Booking" plugin.

**Usage Instructions:**

1.  **Access the API Endpoints:** After activating the plugin, you can access the API endpoints using tools like Postman or `curl`.
2.  **Base URL:** The base URL for the API is `your-wordpress-site/wp-json/radius-booking/v1/`.  Replace `your-wordpress-site` with your actual WordPress site URL.
3.  **Authentication:** By default, the API uses the `edit_posts` capability for permission checks. You may need to be logged in as an administrator (or have the `edit_posts` capability) to access the endpoints.
4.  **Available Endpoints:**

    *   `/appointments`:
        *   `GET`: Get a list of appointments.
        *   `POST`: Create a new appointment.
    *   `/appointments/{id}`:
        *   `GET`: Get a specific appointment.
        *   `PUT` or `PATCH`: Update an existing appointment.
        *   `DELETE`: Delete an appointment.
    *   `/appointments/upcoming`:
        *   `GET`: Get a list of upcoming appointments.
    *   `/customers`:
        *   `GET`: Get a list of customers.
        *   `POST`: Create a new customer.
    *   `/customers/{id}`:
        *   `GET`: Get a specific customer.
        *   `PUT` or `PATCH`: Update an existing customer.
        *   `DELETE`: Delete a customer.
    *   `/employees`:
        *   `GET`: Get a list of employees.
        *   `POST`: Create a new employee.
    *   `/employees/{id}`:
        *   `GET`: Get a specific employee.
        *   `PUT` or `PATCH`: Update an existing employee.
        *   `DELETE`: Delete an employee.

**Extending the Plugin:**

1.  **Adding a New Resource:**
    *   Create a new controller class that extends `BaseController`.
    *   Create a new route registrar class that extends `BaseRouteRegistrar`.
    *   Add the new route registrar class to the `$routeRegistrars` array in `ApiRegistrar.php`.
2.  **Adding Custom Routes:**
    *   In your route registrar class, override the `register_custom_routes()` method.
    *   Use the `register_rest_route()` function to register the new routes.
    *   Create corresponding methods in your controller to handle the custom routes.
3.  **Implementing API Logic:**
    *   Override the methods in your controller classes to implement the specific logic for your API.
    *   Use the `$wpdb` object to interact with the WordPress database.
    *   Use the `RequestHelper` and `ResponseHelper` classes to simplify request handling and response creation.

**Important Considerations:**

*   **Error Handling:** Implement proper error handling in your controllers to provide informative error messages to API clients.
*   **Data Sanitization and Validation:** Thoroughly sanitize and validate all input data to prevent security vulnerabilities.
*   **Authentication:** Implement proper authentication (e.g., using API keys, JWT, or OAuth) for production environments.
*   **Testing:** Test your API endpoints thoroughly after making changes.

This comprehensive package provides a solid foundation for building a powerful and flexible booking plugin with a dynamic REST API.  Remember to replace the placeholder comments with your actual implementation logic. Good luck!
