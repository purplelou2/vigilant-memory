# Vigilant Memory

A Craft CMS project.

## Getting Started

### Prerequisites

- PHP 8.0+
- Composer
- MySQL 5.7+ or PostgreSQL 10+

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/purplelou2/vigilant-memory.git
   cd vigilant-memory
   ```

2. Install dependencies:
   ```bash
   composer install
   ```

3. Copy the environment configuration:
   ```bash
   cp .env.example .env
   ```

4. Update `.env` with your database and application settings.

5. Initialize Craft:
   ```bash
   php craft install
   ```

### Development

Run the development server:
```bash
php craft serve
```

Access the control panel at `http://localhost:8080/admin`

### Building Assets

```bash
npm install
npm run dev
```

## Project Structure

```
.
├── craft/              # Craft CMS application files
├── web/                # Web root (publicly accessible)
├── config/             # Configuration files
├── src/                # Custom plugins, modules, and extensions
└── storage/            # Runtime files (cache, logs, etc.)
```

## License

See LICENSE file for details.
