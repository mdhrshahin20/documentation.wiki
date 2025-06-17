> A full-stack breakdown of the `Location` module structure and responsibilities, following Laravel-style architecture:  
> `Model → Repository → Resource → Service → Controller`

---

## 📁 Generated Structure Overview

```
includes/
│
├── Models/
│   └── Location.php
│
├── Repositories/
│   └── LocationRepository.php
│
├── Resources/
│   └── LocationResource.php
│
├── Services/
│   └── LocationService.php
│
├── Controllers/
│   └── Api/
│       └── LocationController.php
│
├── Databases/
│   └── Table/
│       └── LocationsTable.php
```

---

## 🧩 1. Migration: `LocationsTable`

### ✅ Command
```bash
wp radius artisan make:table Locations
```

### 📄 Sample Schema

```php
public function up( Builder $table ) {
    $table->id();
    $table->string( 'title' );
    $table->text( 'address' );
    $table->string( 'email' )->nullable();
    $table->string( 'phone' )->nullable();
    $table->string( 'image' )->nullable();
    $table->enum( 'status', [ 'active', 'inactive' ] )->default( 'active' );
    $table->timestamps();
}
```

### 🔧 Usage

```bash
wp radius artisan migrate
```

To delete:
```bash
wp radius artisan delete:table LocationsTable
```

---

## 🧱 2. Model: `Location`

### ✅ Command
```bash
wp radius artisan make:model Location
```

### 📄 Responsibilities

- Represents the `locations` database table.
- Defines relationships like `services()`, `employees()`.

### 📄 Sample

```php
class Location extends BaseModel {
    protected string $table = 'locations';
    protected array $fillable = [ 'title', 'address', 'email', 'phone', 'image', 'status' ];

    public function services() {
        return $this->hasMany( Service::class, 'location_id' );
    }

    public function employees() {
        return $this->hasMany( Employee::class, 'location_id' );
    }
}
```

---

## 📦 3. Repository: `LocationRepository`

### ✅ Command
```bash
wp radius artisan make:repository LocationRepository
```

### 📄 Responsibilities

- Abstracts database queries.
- Contains methods like `all()`, `find()`, `create()`, `update()`, `delete()`.

### 📄 Sample

```php
class LocationRepository extends BaseRepository {
    protected string $model = Location::class;
}
```

---

## 🧩 4. Resource: `LocationResource`

### ✅ Command
```bash
wp radius artisan make:resource LocationResource
```

### 📄 Responsibilities

- Transforms model data for API responses.

### 📄 Sample

```php
public function transform( $location ): array {
    return [
        'id'         => $location->id,
        'title'      => $location->title,
        'address'    => $location->address,
        'email'      => $location->email,
        'phone'      => $location->phone,
        'image'      => $location->image,
        'status'     => $location->status,
        'created_at' => $location->created_at,
        'updated_at' => $location->updated_at,
        'services'   => $this->whenLoaded( 'services', $location ),
        'employees'  => $this->whenLoaded( 'employees', $location ),
    ];
}
```

---

## 🧠 5. Service: `LocationService`

### ✅ Command
```bash
wp radius artisan make:service LocationService
```

### 📄 Responsibilities

- Business logic layer between controller and repository.
- Validates and prepares data.
- Reusable for API, CLI, Scheduler, etc.

### 📄 Sample

```php
public function createLocation( $data ) {
    return $this->locationRepo->create( $data );
}

public function updateLocation( $id, $data ) {
    return $this->locationRepo->update( $id, $data );
}
```

---

## 🧭 6. Controller: `LocationController`

### ✅ Command
```bash
wp radius artisan make:controller LocationController
```

### 📄 Responsibilities

- REST API endpoints: `index`, `show`, `store`, `update`, `destroy`.
- Uses Service and returns Resource responses.

### 📄 Sample

```php
public function index( WP_REST_Request $request ) {
    $locations = $this->locationService->getAll();
    return $this->collection( $locations, LocationResource::class );
}

public function store( WP_REST_Request $request ) {
    $data = $request->get_params();
    $location = $this->locationService->createLocation( $data );
    return $this->resource( $location, LocationResource::class );
}
```

---

## 🔗 Relationships Overview

```mermaid
graph TD
  Location --> Employee
  Location --> Service
```

---

## 🚀 API Routes Example

| Method | Route                    | Description        |
|--------|--------------------------|--------------------|
| GET    | `/radius/v1/locations`   | List all           |
| POST   | `/radius/v1/locations`   | Create             |
| GET    | `/radius/v1/locations/1` | Show               |
| PUT    | `/radius/v1/locations/1` | Update             |
| DELETE | `/radius/v1/locations/1` | Delete             |

---

## ✅ Best Practices

- Always use Service layer for logic (don’t talk to repo from controller directly).
- Use `LocationResource` for output formatting.
- Register your API routes in a centralized registrar or `RouteServiceProvider`.


## Usage Examples and Bootstrap Code

Replace your original WP-CLI command registration code with this:

### Basic Usage

```php
if ( defined( 'WP_CLI' ) && WP_CLI ) {
    $command_registry = new \RadiusTheme\RadiusBooking\Core\CommandRegistry();
    $command_registry->init();
}
```
### Advanced Usage with Custom Commands

```
if ( defined( 'WP_CLI' ) && WP_CLI ) {
    $command_registry = new \RadiusTheme\RadiusBooking\Core\CommandRegistry();
    
    // Add custom commands
    $command_registry
        ->addCommand('make:helper', 'MakeHelperCommand')
        ->addCommand('make:seeder', 'MakeSeederCommand')
        ->removeCommand('delete:table') // Remove unwanted command
        ->init();
    
    // Debug: Show registered commands
    if ( WP_DEBUG ) {
        WP_CLI::debug( 'Registered ' . $command_registry->getCommandCount() . ' commands' );
    }
}

```

### Integration with Dependency Injection Container

```
// In your service provider or bootstrap file
$container->singleton('command.registry', function() {
    return new \RadiusTheme\RadiusBooking\Core\CommandRegistry();
});

// Later in your code
$registry = $container->get('command.registry');
$registry->addCommand('custom:command', 'CustomCommand')->init();

```