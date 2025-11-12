# ERPNext Setup and Development Guide

## Overview

ERPNext is a powerful, open-source ERP (Enterprise Resource Planning) system built on the Frappe Framework. It provides comprehensive business management capabilities including accounting, inventory management, CRM, manufacturing, projects, and more.

This guide covers how to set up and run ERPNext, as well as how to develop new modules for it.

## Prerequisites

### System Requirements
- **Operating System**: Linux, macOS, or Windows (with WSL)
- **Python**: 3.10 or higher
- **Node.js**: 18.x or higher
- **Database**: MariaDB 10.3+ or PostgreSQL
- **Redis**: For caching and background jobs
- **Git**: For version control

### Development Tools
- **Frappe Bench**: CLI tool for managing Frappe applications
- **Yarn**: For managing frontend dependencies

## Installation Methods

### Option 1: Docker (Recommended for Production)

ERPNext provides official Docker images for easy deployment:

```bash
# Clone the Frappe Docker repository
git clone https://github.com/frappe/frappe_docker
cd frappe_docker

# Run with Docker Compose
docker compose -f pwd.yml up -d
```

After setup, access ERPNext at `http://localhost:8080` with default credentials:
- Username: Administrator
- Password: admin

### Option 2: Manual Installation with Bench (Recommended for Development)

#### 1. Install Frappe Bench

```bash
# Install bench CLI
pip install frappe-bench

# Initialize bench (this installs all prerequisites)
bench init frappe-bench
cd frappe-bench
```

#### 2. Create a New Site

```bash
# Start the bench services
bench start

# In a new terminal, create a site
bench new-site erpnext.localhost
```

#### 3. Install ERPNext App

```bash
# Get the ERPNext app
bench get-app https://github.com/frappe/erpnext

# Install ERPNext on your site
bench --site erpnext.localhost install-app erpnext
```

#### 4. Access ERPNext

Open `http://erpnext.localhost:8000/app` in your browser.

## Development Setup

### Setting Up Development Environment

1. **Clone the Repository**
```bash
git clone https://github.com/frappe/erpnext.git
cd erpnext
```

2. **Install Dependencies**
```bash
# Install Python dependencies
pip install -e .

# Install Node.js dependencies
cd erpnext/public
yarn install
```

3. **Setup Bench for Development**
```bash
# Create a bench directory
mkdir ~/frappe-bench
cd ~/frappe-bench

# Initialize bench
bench init --frappe-path ~/path/to/frappe .

# Get ERPNext app
bench get-app ~/path/to/erpnext
```

4. **Create Development Site**
```bash
# Create site
bench new-site dev.localhost

# Install ERPNext
bench --site dev.localhost install-app erpnext

# Start development server
bench start
```

### Project Structure

```
erpnext/
├── accounts/           # Accounting module
├── assets/             # Asset management
├── buying/             # Purchase management
├── crm/                # Customer relationship management
├── manufacturing/      # Production management
├── projects/           # Project management
├── selling/            # Sales management
├── stock/              # Inventory management
├── support/            # Support ticketing
├── telephony/          # Call management
├── utilities/          # Utility functions
├── setup/              # Installation and setup
├── patches/            # Database migration patches
├── templates/          # Jinja templates
├── public/             # Static assets
└── __init__.py
```

## Running ERPNext

### Starting the Development Server

```bash
# From your bench directory
bench start
```

This starts:
- Frappe web server on port 8000
- SocketIO server for real-time updates
- Background job workers
- File watcher for automatic reloads

### Accessing the Application

- **Web Interface**: http://localhost:8000
- **API**: http://localhost:8000/api
- **Documentation**: http://localhost:8000/docs

### Default Login Credentials

- Username: Administrator
- Password: (set during site creation, default is 'admin')

## Creating New Modules

### Understanding DocTypes

ERPNext modules are built around **DocTypes**, which are data models that define:
- Database tables
- Forms and views
- Business logic
- Permissions

Each DocType consists of:
- **JSON file**: Metadata (fields, permissions, etc.)
- **Python file**: Business logic and methods
- **JavaScript file**: Client-side logic (optional)
- **Test files**: Unit tests

### Step-by-Step Guide to Create a New Module

#### 1. Create Module Directory Structure

```bash
# Create module directory
mkdir erpnext/your_module

# Create __init__.py
touch erpnext/your_module/__init__.py

# Create hooks.py for module configuration
touch erpnext/your_module/hooks.py
```

#### 2. Create a Basic DocType

Create a directory for your DocType:

```bash
mkdir erpnext/your_module/doctype/your_doctype
cd erpnext/your_module/doctype/your_doctype

# Create required files
touch __init__.py
touch your_doctype.json
touch your_doctype.py
touch test_your_doctype.py
```

#### 3. Define DocType JSON

Example `your_doctype.json`:

```json
{
  "actions": [],
  "autoname": "field:title_field",
  "creation": "2024-01-01 00:00:00.000000",
  "doctype": "DocType",
  "engine": "InnoDB",
  "field_order": [
    "title_field",
    "description"
  ],
  "fields": [
    {
      "fieldname": "title_field",
      "fieldtype": "Data",
      "in_list_view": 1,
      "label": "Title",
      "reqd": 1
    },
    {
      "fieldname": "description",
      "fieldtype": "Text",
      "label": "Description"
    }
  ],
  "in_create": 1,
  "modified": "2024-01-01 00:00:00.000000",
  "modified_by": "Administrator",
  "module": "Your Module",
  "name": "Your DocType",
  "naming_rule": "By fieldname",
  "owner": "Administrator",
  "permissions": [
    {
      "create": 1,
      "delete": 1,
      "email": 1,
      "export": 1,
      "print": 1,
      "read": 1,
      "report": 1,
      "role": "System Manager",
      "share": 1,
      "write": 1
    }
  ],
  "sort_field": "creation",
  "sort_order": "DESC",
  "states": [],
  "title_field": "title_field",
  "track_changes": 1
}
```

#### 4. Implement Python Logic

Example `your_doctype.py`:

```python
import frappe
from frappe.model.document import Document

class YourDocType(Document):
    def validate(self):
        # Add validation logic here
        if not self.title_field:
            frappe.throw("Title Field is required")

    def before_save(self):
        # Add pre-save logic here
        self.description = self.description.upper() if self.description else ""
```

#### 5. Create Tests

Example `test_your_doctype.py`:

```python
import unittest
import frappe
from erpnext.your_module.doctype.your_doctype.your_doctype import YourDocType

class TestYourDocType(unittest.TestCase):
    def setUp(self):
        # Setup test data
        pass

    def test_validation(self):
        # Test validation logic
        doc = frappe.get_doc({
            "doctype": "Your DocType",
            "title_field": "Test"
        })
        self.assertTrue(doc.validate())

    def tearDown(self):
        # Clean up test data
        pass
```

#### 6. Register Module in Hooks

Update `erpnext/your_module/hooks.py`:

```python
app_name = "erpnext"
app_title = "ERPNext"
app_publisher = "Frappe Technologies"
app_description = "Your Module Description"
app_icon = "octicon octicon-file-directory"
app_color = "grey"
app_email = "info@frappe.io"
app_license = "GPL-3.0"

# DocTypes
doctype_list = [
    {
        "name": "Your DocType",
        "module": "Your Module"
    }
]

# Permissions
permission_list = [
    {
        "name": "Your Module",
        "category": "Modules",
        "label": "Your Module"
    }
]

# Reports
report_list = []

# Includes in <head>
# app_include_css = "/assets/your_module/css/your_module.css"
# app_include_js = "/assets/your_module/js/your_module.js"
```

#### 7. Install and Migrate

```bash
# Install the app on your site
bench --site dev.localhost install-app erpnext

# Run migrations
bench --site dev.localhost migrate
```

### Best Practices for Module Development

1. **Follow Naming Conventions**
   - Use snake_case for field names
   - Use PascalCase for class names
   - Use kebab-case for file names

2. **Implement Proper Validation**
   - Use `validate()` method for field validation
   - Use `before_save()` for data manipulation
   - Throw meaningful error messages

3. **Write Comprehensive Tests**
   - Test all business logic
   - Test validation rules
   - Test edge cases

4. **Use Frappe's ORM Features**
   - Leverage child tables for related data
   - Use link fields for relationships
   - Implement proper permissions

5. **Follow MVC Pattern**
   - Keep business logic in Python files
   - Use JavaScript for UI enhancements
   - Use Jinja templates for custom views

## Common Development Commands

```bash
# Create new site
bench new-site [sitename]

# Install app
bench --site [sitename] install-app [appname]

# Run migrations
bench --site [sitename] migrate

# Clear cache
bench --site [sitename] clear-cache

# Run tests
bench --site [sitename] run-tests --doctype [doctype]

# Export fixtures
bench --site [sitename] export-fixtures

# Import fixtures
bench --site [sitename] import-fixtures
```

## Troubleshooting

### Common Issues

1. **Port Already in Use**
   ```bash
   # Kill process using port 8000
   lsof -ti:8000 | xargs kill -9
   ```

2. **Database Connection Issues**
   - Ensure MariaDB is running
   - Check database credentials in site_config.json

3. **Permission Errors**
   - Run commands with appropriate user permissions
   - Check file ownership in bench directory

4. **Module Not Loading**
   - Clear cache: `bench --site [sitename] clear-cache`
   - Restart bench: `bench restart`

## Resources

- [Official Documentation](https://docs.erpnext.com/)
- [Frappe Framework Docs](https://frappeframework.com/docs)
- [Community Forum](https://discuss.frappe.io/)
- [GitHub Repository](https://github.com/frappe/erpnext)
- [Frappe School](https://frappe.school/)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Write tests
5. Submit a pull request

Follow the [Contribution Guidelines](https://github.com/frappe/erpnext/wiki/Contribution-Guidelines) for detailed instructions.