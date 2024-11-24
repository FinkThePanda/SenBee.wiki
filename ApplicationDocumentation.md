# Company Manager Application Documentation

## Frontend Components

### 1. Search Component

```jsx
class SearchComponent {
    Elements:
    - searchInput: Text input for search terms
    - searchField: Dropdown for field selection
    - sortField: Dropdown for sort field
    - sortOrder: Dropdown for sort direction

    Functionality:
    - Real-time search filtering
    - Field-specific searching
    - Multi-field sorting
    - Client-side caching
}
```

### 2. Company Display Component

```jsx
class CompanyDisplay {
    Template Structure:
    - Company card
    - Company details section
    - Action buttons

    Data Display:
    - Company name
    - CVR number
    - Contact information
    - Address details
    - Last sync status
}
```

### 3. Form Component

```jsx
class FormComponent {
    Validation:
    - CVR format (8 digits)
    - Duplicate checking
    - Real-time input sanitization

    Error Handling:
    - Input validation errors
    - API errors
    - Network errors
}
```

## Backend Components

### 1. Database Manager

```php
class Database {
    Configuration:
    - SQLite connection
    - PDO implementation
    - Prepared statements

    Error Handling:
    - Connection errors
    - Query errors
    - Transaction management
}
```

### 2. API Integration

```php
class CVRAPIClient {
    Features:
    - Company data fetching
    - Error handling
    - Rate limiting
    - Response caching

    Security:
    - SSL verification
    - Request validation
    - Response sanitization
}
```