# Python dotenv Complete Reference Card

## Overview

Python dotenv is a library that reads key-value pairs from `.env` files and loads them as environment variables. It's particularly useful for managing configuration in development environments.

**Installation:**
```bash
pip install python-dotenv
```

## Basic Usage

### Simple Example
```python
from dotenv import load_dotenv
import os

# Load environment variables from .env file
load_dotenv()

# Access variables
database_url = os.getenv('DATABASE_URL')
secret_key = os.getenv('SECRET_KEY', 'default-secret')
```

### .env File Format
```bash
# This is a comment
DATABASE_URL=postgresql://user:password@localhost/dbname
SECRET_KEY=your-secret-key-here
DEBUG=True
PORT=5000

# Quotes are optional but useful for values with spaces
API_KEY="sk-1234567890abcdef"
APP_NAME='My Application'

# Multi-line values (use quotes)
PRIVATE_KEY="-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC7...
-----END PRIVATE KEY-----"
```

## Core Functions Reference

### load_dotenv()

**Purpose:** Load environment variables from a .env file

**Signature:**
```python
load_dotenv(dotenv_path=None, stream=None, verbose=False, override=False, interpolate=True, encoding=None)
```

**Parameters:**
- `dotenv_path` (str): Path to .env file (default: searches for .env in current and parent directories)
- `stream` (IO): Stream to read from instead of file
- `verbose` (bool): Print debug information
- `override` (bool): Override existing environment variables
- `interpolate` (bool): Enable variable interpolation
- `encoding` (str): File encoding (default: UTF-8)

**Examples:**
```python
# Basic usage
load_dotenv()

# Specific file path
load_dotenv('/path/to/custom.env')

# Override existing environment variables
load_dotenv(override=True)

# Verbose mode for debugging
load_dotenv(verbose=True)

# Different encoding
load_dotenv(encoding='latin-1')
```

### find_dotenv()

**Purpose:** Find the path to a .env file

**Signature:**
```python
find_dotenv(filename='.env', raise_error_if_not_found=False, usecwd=False)
```

**Examples:**
```python
from dotenv import find_dotenv

# Find .env file
env_path = find_dotenv()
print(f"Found .env at: {env_path}")

# Find custom filename
config_path = find_dotenv('config.env')

# Raise error if not found
env_path = find_dotenv(raise_error_if_not_found=True)

# Use current working directory instead of script directory
env_path = find_dotenv(usecwd=True)
```

### dotenv_values()

**Purpose:** Load variables from .env file into a dictionary without setting environment variables

**Signature:**
```python
dotenv_values(dotenv_path=None, stream=None, verbose=False, interpolate=True, encoding=None)
```

**Examples:**
```python
from dotenv import dotenv_values

# Load into dictionary
config = dotenv_values('.env')
print(config['DATABASE_URL'])

# Merge with environment variables
config = {
    **dotenv_values('.env.shared'),  # load shared variables
    **dotenv_values('.env.secret'),  # load secret variables
    **os.environ,  # override with environment variables
}
```

### get_key()

**Purpose:** Get a specific key from a .env file

**Signature:**
```python
get_key(dotenv_path, key_to_get, encoding=None)
```

**Examples:**
```python
from dotenv import get_key

# Get specific key
secret = get_key('.env', 'SECRET_KEY')
port = get_key('.env', 'PORT')
```

### set_key()

**Purpose:** Set or update a key in a .env file

**Signature:**
```python
set_key(dotenv_path, key_to_set, value_to_set, quote_mode='auto', export=False, encoding=None)
```

**Examples:**
```python
from dotenv import set_key

# Set a new key
set_key('.env', 'NEW_VARIABLE', 'new_value')

# Update existing key
set_key('.env', 'SECRET_KEY', 'updated-secret')

# Control quoting
set_key('.env', 'QUOTED_VAR', 'value with spaces', quote_mode='always')

# Export format
set_key('.env', 'EXPORTED_VAR', 'value', export=True)
```

### unset_key()

**Purpose:** Remove a key from a .env file

**Signature:**
```python
unset_key(dotenv_path, key_to_unset, quote_mode='auto', encoding=None)
```

**Examples:**
```python
from dotenv import unset_key

# Remove a key
success = unset_key('.env', 'OLD_VARIABLE')
if success:
    print("Key removed successfully")
```

## Methods Reference Table

| Method | Purpose | Returns | Key Parameters |
|--------|---------|---------|----------------|
| `load_dotenv()` | Load .env variables into environment | `bool` | `dotenv_path`, `override`, `verbose` |
| `find_dotenv()` | Find .env file path | `str` | `filename`, `raise_error_if_not_found` |
| `dotenv_values()` | Load variables into dictionary | `dict` | `dotenv_path`, `interpolate` |
| `get_key()` | Get single variable value | `str\|None` | `dotenv_path`, `key_to_get` |
| `set_key()` | Set/update variable in file | `tuple[bool, str, str]` | `key_to_set`, `value_to_set`, `quote_mode` |
| `unset_key()` | Remove variable from file | `tuple[bool, str]` | `key_to_unset` |

## Advanced Usage Patterns

### Multiple Environment Files
```python
from dotenv import load_dotenv
import os

# Load multiple files in order (later files override earlier ones)
load_dotenv('.env.default')
load_dotenv('.env.local', override=True)

# Environment-specific loading
environment = os.getenv('ENVIRONMENT', 'development')
load_dotenv(f'.env.{environment}')
```

### Variable Interpolation
```bash
# In .env file
BASE_URL=https://api.example.com
API_V1_URL=${BASE_URL}/v1
DATABASE_URL=postgresql://${DB_USER}:${DB_PASS}@${DB_HOST}/${DB_NAME}
```

```python
# Interpolation is enabled by default
load_dotenv(interpolate=True)
```

### Configuration Class Pattern
```python
from dotenv import load_dotenv
import os

load_dotenv()

class Config:
    SECRET_KEY = os.getenv('SECRET_KEY', 'dev-secret-key')
    DATABASE_URL = os.getenv('DATABASE_URL', 'sqlite:///app.db')
    MAIL_SERVER = os.getenv('MAIL_SERVER', 'localhost')
    MAIL_PORT = int(os.getenv('MAIL_PORT', 587))
    MAIL_USE_TLS = os.getenv('MAIL_USE_TLS', 'true').lower() == 'true'
    
    @staticmethod
    def init_app(app):
        pass

class DevelopmentConfig(Config):
    DEBUG = True
    
class ProductionConfig(Config):
    DEBUG = False

config = {
    'development': DevelopmentConfig,
    'production': ProductionConfig,
    'default': DevelopmentConfig
}
```

### Flask Integration
```python
from flask import Flask
from dotenv import load_dotenv
import os

load_dotenv()

app = Flask(__name__)
app.config['SECRET_KEY'] = os.getenv('SECRET_KEY')
app.config['DATABASE_URL'] = os.getenv('DATABASE_URL')

# Or using from_object
class Config:
    SECRET_KEY = os.getenv('SECRET_KEY')
    SQLALCHEMY_DATABASE_URI = os.getenv('DATABASE_URL')

app.config.from_object(Config)
```

### Django Integration
```python
# In settings.py
from dotenv import load_dotenv
import os

load_dotenv()

SECRET_KEY = os.getenv('SECRET_KEY')
DEBUG = os.getenv('DEBUG', 'False').lower() == 'true'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.getenv('DB_NAME'),
        'USER': os.getenv('DB_USER'),
        'PASSWORD': os.getenv('DB_PASSWORD'),
        'HOST': os.getenv('DB_HOST', 'localhost'),
        'PORT': os.getenv('DB_PORT', '5432'),
    }
}
```

### Type Conversion Helpers
```python
import os
from dotenv import load_dotenv

load_dotenv()

def get_bool_env(key, default=False):
    """Convert environment variable to boolean."""
    value = os.getenv(key, str(default)).lower()
    return value in ('true', '1', 'yes', 'on')

def get_int_env(key, default=0):
    """Convert environment variable to integer."""
    try:
        return int(os.getenv(key, default))
    except ValueError:
        return default

def get_list_env(key, default=None, separator=','):
    """Convert environment variable to list."""
    value = os.getenv(key)
    if value is None:
        return default or []
    return [item.strip() for item in value.split(separator)]

# Usage
DEBUG = get_bool_env('DEBUG', False)
PORT = get_int_env('PORT', 8000)
ALLOWED_HOSTS = get_list_env('ALLOWED_HOSTS', ['localhost'])
```

## Best Practices

### File Naming Conventions
- `.env` - Default development environment
- `.env.local` - Local overrides (add to .gitignore)
- `.env.development` - Development-specific settings
- `.env.testing` - Test environment settings
- `.env.production` - Production settings (never commit)
- `.env.example` - Template file (commit this)

### Security Guidelines
```python
# Always use defaults for non-sensitive data
DATABASE_URL = os.getenv('DATABASE_URL', 'sqlite:///default.db')

# For sensitive data, make it required
SECRET_KEY = os.getenv('SECRET_KEY')
if not SECRET_KEY:
    raise ValueError("SECRET_KEY environment variable is required")

# Use different files for different sensitivity levels
load_dotenv('.env.public')      # Non-sensitive, can be committed
load_dotenv('.env.secret')      # Sensitive, never commit
```

### Error Handling
```python
from dotenv import load_dotenv, find_dotenv
import os

try:
    # Try to find and load .env file
    env_path = find_dotenv(raise_error_if_not_found=True)
    load_dotenv(env_path, verbose=True)
except Exception as e:
    print(f"Warning: Could not load .env file: {e}")
    # Continue with default values or system environment variables

# Validate required variables
required_vars = ['SECRET_KEY', 'DATABASE_URL']
missing_vars = [var for var in required_vars if not os.getenv(var)]

if missing_vars:
    raise ValueError(f"Missing required environment variables: {missing_vars}")
```

### Testing Setup
```python
import pytest
from dotenv import load_dotenv
import os

@pytest.fixture(autouse=True)
def setup_test_env():
    """Load test environment variables before each test."""
    # Load test-specific environment
    load_dotenv('.env.test', override=True)
    
    # Set test-specific overrides
    os.environ['TESTING'] = 'true'
    os.environ['DATABASE_URL'] = 'sqlite:///:memory:'
    
    yield
    
    # Cleanup if needed
    os.environ.pop('TESTING', None)
```

## Common Patterns and Recipes

### Conditional Loading
```python
from dotenv import load_dotenv
import os

# Only load .env in development
if os.getenv('ENVIRONMENT') != 'production':
    load_dotenv()
```

### Hierarchical Configuration
```python
# Load in order of precedence (later overrides earlier)
load_dotenv('.env.defaults')           # Base defaults
load_dotenv('.env.development')        # Environment-specific
load_dotenv('.env.local', override=True)  # Local overrides
```

### Dynamic Environment File Selection
```python
import os
from dotenv import load_dotenv

environment = os.getenv('APP_ENV', 'development')
env_files = [
    '.env',
    f'.env.{environment}',
    '.env.local'
]

for env_file in env_files:
    if os.path.exists(env_file):
        load_dotenv(env_file, override=True)
        print(f"Loaded {env_file}")
```

This reference card covers all the essential functions, methods, and patterns for using python-dotenv effectively in your projects.
