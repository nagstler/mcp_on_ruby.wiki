# ActiveRecord Storage

RubyMCP provides ActiveRecord storage integration for storing conversations, messages, and content in a relational database. This is particularly useful for Rails applications and other scenarios where you need persistent, reliable storage.

## Table of Contents
- [Installation](#installation)
- [Configuration](#configuration)
  - [Rails Applications](#rails-applications)
  - [Standalone Applications](#standalone-applications)
- [Database Schema](#database-schema)
- [Performance Considerations](#performance-considerations)
- [Data Types](#data-types)
- [Migrations](#migrations)
- [Troubleshooting](#troubleshooting)

## Installation

First, ensure you have ActiveRecord and a database adapter in your Gemfile:

```ruby
gem 'activerecord', '~> 6.1'

# Choose one of the following database adapters:
gem 'sqlite3', '~> 1.4'      # SQLite
# gem 'pg', '~> 1.2'         # PostgreSQL
# gem 'mysql2', '~> 0.5'     # MySQL
```

Then run:

```bash
bundle install
```

## Configuration

### Rails Applications

In a Rails application, the ActiveRecord storage adapter will automatically use your application's database connection:

```ruby
# config/initializers/ruby_mcp.rb
RubyMCP.configure do |config|
  config.providers = {
    openai: { api_key: ENV['OPENAI_API_KEY'] }
  }
  
  config.storage = :active_record
  config.active_record = {
    table_prefix: "mcp_#{Rails.env}_"  # Environment-specific prefix
  }
end
```

### Standalone Applications

For applications without Rails, you'll need to provide database connection details:

```ruby
RubyMCP.configure do |config|
  config.providers = {
    openai: { api_key: ENV['OPENAI_API_KEY'] }
  }
  
  config.storage = :active_record
  config.active_record = {
    connection: {
      adapter: 'sqlite3',
      database: 'db/mcp.sqlite3'
    },
    table_prefix: 'mcp_'
  }
end
```

## Database Schema

The ActiveRecord storage adapter creates the following tables:

### Contexts Table
```
{prefix}contexts
- id (integer, primary key)
- external_id (string, indexed, unique)
- metadata (text, JSON-encoded)
- created_at (timestamp)
- updated_at (timestamp)
```

### Messages Table
```
{prefix}messages
- id (integer, primary key)
- context_id (integer, foreign key, indexed)
- external_id (string)
- role (string)
- content (text)
- metadata (text, JSON-encoded)
- created_at (timestamp)
- updated_at (timestamp)
```

### Contents Table
```
{prefix}contents
- id (integer, primary key)
- context_id (integer, foreign key, indexed)
- external_id (string)
- data_binary (binary)
- data_json (text, JSON-encoded)
- content_type (string)
- created_at (timestamp)
- updated_at (timestamp)
```

The adapter automatically creates these tables and indexes the first time you use it. The `table_prefix` configuration option is used to prefix all table names, helping to avoid conflicts with existing tables in your database.

## Performance Considerations

- The ActiveRecord storage adapter uses proper indexing for common queries
- For high-volume applications, consider adding additional indexes based on your access patterns
- The adapter supports pagination for listing contexts using the `limit` and `offset` parameters
- Large binary content (like files) is stored in the database, which may impact performance for very large files

## Data Types

The adapter handles different types of data appropriately:

- **Text Data**: Stored as plain text in the database
- **Binary Data**: Stored in a binary column
- **JSON Data**: Stored as JSON text and properly converted back to Ruby hashes with symbolized keys
- **Nested Data Structures**: Supported through JSON serialization

## Migrations

If you prefer to manage your database schema with migrations instead of having tables auto-created, you can create a migration like this:

```ruby
# db/migrate/20230501000000_create_mcp_tables.rb
class CreateMcpTables < ActiveRecord::Migration[6.1]
  def change
    create_table :mcp_contexts do |t|
      t.string :external_id, null: false
      t.text :metadata, default: '{}'
      t.timestamps
      
      t.index :external_id, unique: true
      t.index :updated_at
    end
    
    create_table :mcp_messages do |t|
      t.references :context, null: false, foreign_key: { to_table: :mcp_contexts, on_delete: :cascade }
      t.string :external_id, null: false
      t.string :role, null: false
      t.text :content, null: false
      t.text :metadata, default: '{}'
      t.timestamps
      
      t.index [:context_id, :external_id], unique: true
    end
    
    create_table :mcp_contents do |t|
      t.references :context, null: false, foreign_key: { to_table: :mcp_contexts, on_delete: :cascade }
      t.string :external_id, null: false
      t.binary :data_binary
      t.text :data_json
      t.string :content_type
      t.timestamps
      
      t.index [:context_id, :external_id], unique: true
    end
  end
end
```

## Troubleshooting

### Common Issues

**Tables not being created**
- Ensure the database user has permissions to create tables
- Check if the tables already exist with the same prefix

**"ActiveRecord is not available"**
- Add `gem 'activerecord'` to your Gemfile
- Run `bundle install`

**Foreign key constraints errors**
- When manually deleting records, remember that there are foreign key constraints between tables
- Use the `delete_context` method to properly delete a context and all related data

**Symbol key issues**
- The adapter automatically converts string keys to symbols in metadata and JSON content
- If you're seeing issues with keys, check that you're not mixing string and symbol keys