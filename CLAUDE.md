# CLAUDE.md

This file provides comprehensive guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

빗썸(Bithumb) API 기반 실시간 코인 데이터 수집 및 MySQL 저장 시스템. Node.js CLI 애플리케이션으로 PM2 데몬 프로세스 관리를 지원하며, 안정적인 데이터 수집과 에러 처리를 위한 retry 로직 및 상세한 로깅 시스템을 포함합니다.

**Tech Stack:**
- Runtime: Node.js 16.0.0+
- Database: MySQL 8.0+ with connection pooling
- Process Manager: PM2 5.3.0
- HTTP Client: Axios with retry logic
- Logger: Winston with daily rotation
- CLI Framework: Commander.js

## Directory Structure

```
bithumb-coin-collector/
├── bin/
│   └── coin-collector.js        # CLI executable entry point
├── src/
│   ├── api/
│   │   └── bithumb.js           # Bithumb API client with retry logic
│   ├── config/
│   │   └── database.js          # MySQL connection pool configuration
│   ├── database/
│   │   ├── schema.sql           # Database schema definition
│   │   └── models.js            # Data access layer (4 models)
│   ├── services/
│   │   └── collector.js         # Core data collection service
│   ├── utils/
│   │   └── logger.js            # Winston logger with daily rotation
│   └── index.js                 # Main CLI command definitions
├── scripts/
│   └── setup-database.js        # Database initialization script
├── logs/                        # Generated log files (gitignored)
├── .env.example                 # Environment variables template
├── .gitignore
├── CLAUDE.md                    # This file
├── README.md                    # User-facing documentation
├── ecosystem.config.js          # PM2 daemon configuration
├── package.json
└── package-lock.json
```

## Key Commands

### Development & Testing

```bash
# Install dependencies
npm install

# Database setup (required first time)
npm run db-setup

# Development with hot reload (uses nodemon)
npm run dev

# Run tests
npm test

# Code linting with auto-fix
npm run lint

# API connection test
npm start -- test-api -s BTC

# Database connection test
npm start -- db-test
```

### Production Operations

```bash
# Start data collection in foreground
npm start -- collect -s BTC,ETH,XRP -i 60000

# Start daemon with PM2 (auto-restarts on crash)
npm run daemon

# PM2 daemon management
npm run daemon-status      # Check daemon status
npm run daemon-logs        # View live logs
npm run daemon-stop        # Stop daemon
npm run daemon-restart     # Restart daemon
```

### Data Management Commands

```bash
# Collect all available coins once and exit
npm start -- collect --once

# Check collector health status
npm start -- status

# View collection logs (last 50 entries, errors only)
npm start -- logs -l 50 --errors

# View logs for specific symbol
npm start -- logs -s BTC -l 100

# View collected price data
npm start -- data -s BTC -l 10
```

## Core Architecture

### Component Overview

#### 1. BithumbAPI (`src/api/bithumb.js`)
**Purpose:** HTTP client wrapper for Bithumb Public API

**Key Features:**
- Axios-based HTTP client with custom interceptors
- Exponential backoff retry logic (max 3 attempts by default)
- Request/response logging
- Timeout handling (10s default)
- Error classification (network/API/configuration)

**Public Methods:**
```javascript
// Get ticker for single symbol
await api.getTicker('BTC')  // Returns: ticker data object

// Get all tickers at once
await api.getAllTickers()  // Returns: object with all symbols

// Get orderbook (buy/sell orders)
await api.getOrderbook('BTC', count=5)

// Get transaction history
await api.getTransactionHistory('BTC', count=20)

// Get candlestick data
await api.getCandlestick('BTC', '24h')

// Check API server status
await api.getServerStatus()  // Returns: boolean

// Parse raw ticker to database format
api.parsePriceData(tickerData, 'BTC')  // Returns: normalized object
```

**Error Handling Pattern:**
```javascript
// Uses wrapper for automatic retries
async retryRequest(requestFn, retries = 3)
// Delays between retries: delay * attemptNumber (exponential)
```

#### 2. DataCollector (`src/services/collector.js`)
**Purpose:** Main data collection orchestration service

**Key Features:**
- Interval-based collection scheduling per symbol
- Graceful shutdown handling (SIGINT/SIGTERM)
- Statistics tracking (success rate, uptime, collection count)
- Health check endpoint
- Automatic error logging to database

**Public Methods:**
```javascript
// Start collection for multiple symbols
await collector.start(symbols, interval)

// Collect all coins once (no scheduling)
await collector.collectAllCoinsOnce()

// Stop specific symbol or all
collector.stop(symbol?)

// Get runtime statistics
collector.getStats()  // Returns: { totalCollections, successRate, uptime, ... }

// Health check (API + DB + collector status)
await collector.healthCheck()
```

**Internal Flow:**
1. `start()` → Creates interval for each symbol
2. Each interval calls `collectPriceData(symbol)`
3. `collectPriceData()` → API call → Parse → Database insert
4. Success/error logged to `collection_logs` table
5. Stats updated in memory

#### 3. Database Models (`src/database/models.js`)

**PriceDataModel** - Historical price data operations
```javascript
await PriceDataModel.insert(priceData)
await PriceDataModel.getLatest(symbol, limit=10)
await PriceDataModel.getByTimeRange(symbol, startTime, endTime)
```

**CollectionLogModel** - Audit trail operations
```javascript
await CollectionLogModel.insert({ symbol, status, message, error_details, execution_time })
await CollectionLogModel.getRecentLogs(limit=100)
await CollectionLogModel.getErrorLogs(symbol?, limit=50)
```

**SystemConfigModel** - Configuration key-value store
```javascript
await SystemConfigModel.get(key)
await SystemConfigModel.set(key, value, description?)
await SystemConfigModel.getAll()
```

**CoinsModel** - Supported coins registry
```javascript
await CoinsModel.getAll()
await CoinsModel.addCoin(symbol, name)
```

#### 4. Logger (`src/utils/logger.js`)
**Purpose:** Winston-based logging with daily rotation

**Log Files:**
- `application-YYYY-MM-DD.log` - Info level and above (30d retention)
- `error-YYYY-MM-DD.log` - Error level only (30d retention)
- `debug-YYYY-MM-DD.log` - Debug level (7d retention)
- `exceptions-YYYY-MM-DD.log` - Uncaught exceptions (30d retention)
- `rejections-YYYY-MM-DD.log` - Unhandled promise rejections (30d retention)

**Log Levels:** error, warn, info, debug

**Usage:**
```javascript
const logger = require('./utils/logger');
logger.error('Error message', errorObject);
logger.info('Info message', metadata);
logger.debug('Debug details', data);
```

### Data Flow Diagram

```
User/PM2
   ↓
CLI (src/index.js) → Commander.js commands
   ↓
DataCollector.start(symbols, interval)
   ↓
[Interval Timer per symbol]
   ↓
BithumbAPI.getTicker(symbol)
   ↓
[Retry Logic - max 3 attempts]
   ↓
API Response → parsePriceData()
   ↓
PriceDataModel.insert() → MySQL
   ↓
CollectionLogModel.insert() → Audit log
   ↓
Logger → Daily rotated files
```

## Database Schema

### Tables Overview

**price_data** - Real-time ticker data storage
- Primary key: `id` (BIGINT AUTO_INCREMENT)
- Indexes:
  - `idx_symbol_collected` (symbol, collected_at) - For time-range queries
  - `idx_collected_at` (collected_at) - For chronological queries
  - `idx_symbol` (symbol) - For symbol-specific queries
- Retention: Manual cleanup required (no automatic purging)

**collection_logs** - Audit trail for all collection attempts
- Primary key: `id` (BIGINT AUTO_INCREMENT)
- Status values: 'success', 'error', 'warning'
- Indexes:
  - `idx_symbol_status` (symbol, status)
  - `idx_collected_at` (collected_at)
  - `idx_status` (status)
- JSON column: `error_details` (stores stack traces, metadata)

**coins** - Registry of supported cryptocurrencies
- Primary key: `id` (INT AUTO_INCREMENT)
- Unique constraint: `symbol`
- Pre-populated with: BTC, ETH, XRP, ADA, DOT, LINK, LTC, BCH, XLM, DOGE

**system_config** - Key-value configuration store
- Primary key: `id` (INT AUTO_INCREMENT)
- Unique constraint: `config_key`
- Default configs: default_collection_interval, max_retries, retry_delay, api_timeout

### SQL Injection Prevention
All database queries use **parameterized queries** via `connection.execute(query, values)`. Never use string concatenation for user inputs.

**Good Example:**
```javascript
const query = 'SELECT * FROM price_data WHERE symbol = ? LIMIT ?';
await connection.execute(query, [symbol, limit]);
```

**Bad Example (DO NOT USE):**
```javascript
const query = `SELECT * FROM price_data WHERE symbol = '${symbol}'`; // SQL injection risk!
```

## Configuration

### Environment Variables (.env)

Complete list from `.env.example`:

```env
# Database Connection
DB_HOST=localhost              # MySQL host
DB_PORT=3306                   # MySQL port
DB_USER=root                   # Database user
DB_PASSWORD=your_password      # Database password (REQUIRED)
DB_NAME=bithumb_data          # Database name

# Application Settings
NODE_ENV=production           # Environment: production|development
LOG_LEVEL=info               # Logging level: error|warn|info|debug
LOG_MAX_FILES=30d            # Log retention period
LOG_MAX_SIZE=20m             # Max log file size before rotation

# Bithumb API Configuration
BITHUMB_API_URL=https://api.bithumb.com  # API base URL
API_REQUEST_TIMEOUT=10000                # Request timeout (ms)

# Data Collection Settings
DEFAULT_INTERVAL=60000       # Default collection interval (ms)
MAX_RETRIES=3               # Max API retry attempts
RETRY_DELAY=5000            # Base delay between retries (ms)
```

### PM2 Configuration (ecosystem.config.js)

**Key Settings:**
```javascript
{
  name: 'coin-collector',
  script: 'src/index.js',
  args: 'collect --daemon -s BTC,ETH,XRP,ADA,DOT -i 60000',
  instances: 1,                    // Single instance (no clustering)
  autorestart: true,               // Auto-restart on crash
  max_memory_restart: '1G',        // Restart if memory > 1GB

  // Logs
  error_file: 'logs/pm2-error.log',
  out_file: 'logs/pm2-out.log',
  time: true,                      // Add timestamps

  // Reliability
  cron_restart: '0 3 * * *',      // Daily restart at 3 AM
  restart_delay: 4000,             // Wait 4s before restart
  max_restarts: 10,                // Max restarts within min_uptime
  min_uptime: '10s',               // Min uptime to consider stable
  kill_timeout: 5000,              // SIGTERM timeout before SIGKILL
  wait_ready: true                 // Wait for ready signal
}
```

**To modify default collection symbols:**
Edit `args` in `ecosystem.config.js`, then restart:
```bash
npm run daemon-restart
```

## Error Handling

### API Error Handling

**Network Errors:**
- Timeout: 10 seconds (configurable via `API_REQUEST_TIMEOUT`)
- Retry: Exponential backoff with max 3 attempts
- Delay formula: `RETRY_DELAY * attemptNumber`
- Logged at WARN level on retry, ERROR on final failure

**API Response Errors:**
- Status check: Response must have `status: '0000'` (Bithumb success code)
- Non-0000 status throws error with API message
- Captured in axios response interceptor

**Error Classification:**
```javascript
if (error.response) {
  // HTTP error response (4xx, 5xx)
} else if (error.request) {
  // Network error (timeout, connection refused)
} else {
  // Configuration error (invalid request setup)
}
```

### Database Error Handling

**Connection Pooling:**
- Max connections: 10 (configurable in `src/config/database.js`)
- Wait for connections: `true` (queues requests when pool exhausted)
- No queue limit: `queueLimit: 0`

**Connection Lifecycle:**
```javascript
const connection = await getConnection(); // Acquire from pool
try {
  // Database operations
} finally {
  connection.release(); // ALWAYS release back to pool
}
```

**Common Database Errors:**
- `ER_DUP_ENTRY`: Duplicate key (handle with `INSERT IGNORE` or `ON DUPLICATE KEY UPDATE`)
- `ER_NO_SUCH_TABLE`: Run `npm run db-setup`
- `ER_ACCESS_DENIED_ERROR`: Check DB credentials in `.env`
- Connection timeout: Check MySQL service status

### Process Management

**Graceful Shutdown:**
```javascript
process.on('SIGINT', () => collector.gracefulShutdown());
process.on('SIGTERM', () => collector.gracefulShutdown());
```

**Shutdown Steps:**
1. Stop all interval timers
2. Wait 1 second for in-flight requests
3. Log shutdown message
4. Exit with code 0

**PM2 Auto-Restart Triggers:**
- Uncaught exceptions
- Memory > 1GB
- Manual restart via `npm run daemon-restart`
- Daily cron at 3 AM
- Crash or exit with non-zero code

## Development Patterns

### Adding New CLI Commands

**Pattern:**
```javascript
// src/index.js
program
  .command('your-command')
  .description('Command description')
  .option('-x, --example <value>', 'Option description', 'default')
  .action(async (options) => {
    try {
      // 1. Validate inputs
      // 2. Call service methods
      // 3. Log results
      // 4. Exit on completion (if not daemon)
    } catch (error) {
      logger.error('Command failed:', error);
      process.exit(1);
    }
  });
```

**Best Practices:**
- Always wrap in try-catch
- Validate and sanitize user inputs
- Use logger instead of console.log
- Exit with code 1 on errors
- Provide user-friendly output formatting

### Adding New API Methods

**Pattern:**
```javascript
// src/api/bithumb.js
async newEndpoint(param1, param2) {
  const requestFn = async () => {
    const response = await this.client.get('/public/endpoint', {
      params: { param1, param2 }
    });

    if (response.data.status !== '0000') {
      throw new Error(`API 에러: ${response.data.message || 'Unknown error'}`);
    }

    return response.data.data;
  };

  return await this.retryRequest(requestFn);
}
```

**Requirements:**
- Use `retryRequest()` wrapper for reliability
- Check `status === '0000'`
- Return `response.data.data` (not full response)
- Add logging via interceptors (already configured)

### Database Schema Changes

**Workflow:**
1. Update `src/database/schema.sql`
2. Add/modify model methods in `src/database/models.js`
3. Update `scripts/setup-database.js` if needed
4. Test with: `npm run db-setup` (destructive - drops existing data!)
5. For production: Write migration script (manual SQL)

**Adding New Model Method:**
```javascript
// src/database/models.js
class YourModel {
  static async yourMethod(param) {
    const connection = await getConnection();
    try {
      const query = 'SELECT * FROM table WHERE column = ?';
      const [rows] = await connection.execute(query, [param]);
      return rows;
    } finally {
      connection.release(); // CRITICAL: Always release
    }
  }
}
```

### Adding New Cryptocurrency Support

**Steps:**
1. Insert into `coins` table:
   ```sql
   INSERT INTO coins (symbol, name) VALUES ('NEW', 'New Coin');
   ```

2. Add to PM2 collection args (ecosystem.config.js):
   ```javascript
   args: 'collect --daemon -s BTC,ETH,XRP,NEW -i 60000'
   ```

3. Restart daemon:
   ```bash
   npm run daemon-restart
   ```

**Note:** Bithumb API must support the symbol (check at https://api.bithumb.com/public/ticker/ALL_KRW)

## Code Quality & Style

### Naming Conventions

- **Classes:** PascalCase (`BithumbAPI`, `DataCollector`)
- **Files:** kebab-case (`setup-database.js`)
- **Variables/Functions:** camelCase (`getTicker`, `maxRetries`)
- **Constants:** UPPER_SNAKE_CASE (in .env)
- **Database:** snake_case (table/column names)

### Async/Await Best Practices

**Always use try-catch:**
```javascript
try {
  await asyncOperation();
} catch (error) {
  logger.error('Operation failed:', error);
  throw error; // Re-throw if caller should handle
}
```

**Always release database connections:**
```javascript
const connection = await getConnection();
try {
  // operations
} finally {
  connection.release(); // Even on error!
}
```

### Logging Best Practices

**Log Levels:**
- `debug`: Detailed flow information (enabled in development only)
- `info`: General informational messages
- `warn`: Recoverable errors, retries
- `error`: Errors requiring attention

**Include context:**
```javascript
logger.info('데이터 수집 시작', { symbols, interval });
logger.error('API 요청 실패', { symbol, error: error.message, stack: error.stack });
```

## Testing

**Current State:** Test infrastructure configured but no tests implemented.

**To Add Tests:**
1. Create `__tests__/` directories alongside source files
2. Use Jest framework (already in devDependencies)
3. Run with: `npm test`

**Recommended Test Coverage:**
- API client: Mock axios responses
- Data collector: Mock API and database
- Database models: Use test database
- CLI commands: Mock services

## Monitoring & Troubleshooting

### Health Monitoring

**System Status Check:**
```bash
npm start -- status
```
Output includes:
- API connectivity (✓/✗)
- Database connectivity (✓/✗)
- Collector running status (✓/✗)
- Active symbols list
- Total collections count
- Success rate percentage
- Uptime in seconds
- Last collection timestamp

**PM2 Monitoring:**
```bash
npm run daemon-status  # Process status, CPU, memory
npm run daemon-logs    # Live log streaming
```

### Log Analysis

**Log File Locations:**
- Application logs: `logs/application-YYYY-MM-DD.log`
- Error logs: `logs/error-YYYY-MM-DD.log`
- Debug logs: `logs/debug-YYYY-MM-DD.log` (dev only)
- PM2 logs: `logs/pm2-*.log`

**Query Database Logs:**
```javascript
const logs = await CollectionLogModel.getErrorLogs('BTC', 50);
const recent = await CollectionLogModel.getRecentLogs(100);
```

**Filter PM2 logs:**
```bash
npm run daemon-logs | grep ERROR
npm run daemon-logs | grep BTC
```

### Common Issues & Solutions

**Issue: Database connection fails**
- Check MySQL service: `sudo systemctl status mysql`
- Verify credentials in `.env`
- Test connection: `npm start -- db-test`
- Check connection pool not exhausted (max 10)

**Issue: API requests timing out**
- Check Bithumb API status: https://api.bithumb.com
- Increase timeout in `.env`: `API_REQUEST_TIMEOUT=20000`
- Check network connectivity
- Review retry logs for patterns

**Issue: PM2 daemon keeps restarting**
- Check memory usage: `npm run daemon-status`
- Review error logs: `logs/pm2-error.log`
- Check for uncaught exceptions: `logs/exceptions-*.log`
- Verify database connectivity

**Issue: Disk space filling up**
- Check log sizes: `du -sh logs/`
- Adjust retention: `LOG_MAX_FILES` in `.env`
- Reduce log size: `LOG_MAX_SIZE` in `.env`
- Manually clean old price_data:
  ```sql
  DELETE FROM price_data WHERE collected_at < DATE_SUB(NOW(), INTERVAL 90 DAY);
  ```

**Issue: Missing data for specific symbol**
- Check symbol in PM2 args: `ecosystem.config.js`
- Verify symbol supported by Bithumb API
- Review collection_logs: `npm start -- logs -s SYMBOL --errors`
- Test API directly: `npm start -- test-api -s SYMBOL`

**Issue: High memory usage**
- Default restart at 1GB (see `ecosystem.config.js`)
- Check for memory leaks in custom code
- Review interval settings (too frequent collection)
- Monitor connection pool usage

### Performance Optimization

**Collection Interval Tuning:**
- Default: 60000ms (1 minute)
- Minimum recommended: 10000ms (10 seconds) to avoid rate limiting
- Adjust per-symbol if needed (modify collector.js)

**Database Optimization:**
- Indexes already optimized for common queries
- Consider partitioning `price_data` by date for large datasets
- Archive old data to separate table
- Run `ANALYZE TABLE` periodically

**Memory Optimization:**
- Limit `getLatest()` query results
- Use streaming for large data exports
- Monitor PM2 memory and adjust `max_memory_restart`

## Security Considerations

### SQL Injection Prevention
- **ALWAYS** use parameterized queries
- **NEVER** concatenate user input into SQL strings
- Use `connection.execute(query, [params])` pattern

### Environment Variables
- **NEVER** commit `.env` to git (already in `.gitignore`)
- Use `.env.example` as template
- Rotate database credentials regularly
- Use strong passwords (MySQL password policy)

### API Security
- Bithumb Public API requires no authentication
- Rate limiting handled by retry logic
- No API keys stored (public endpoints only)

### Process Security
- Run as non-root user in production
- Limit PM2 resource usage
- Monitor for unusual API patterns
- Validate all user inputs in CLI commands

## Deployment Checklist

**Initial Setup:**
1. ✓ Install Node.js 16.0.0+
2. ✓ Install MySQL 8.0+
3. ✓ Clone repository
4. ✓ Run `npm install`
5. ✓ Copy `.env.example` to `.env` and configure
6. ✓ Run `npm run db-setup`
7. ✓ Test API: `npm start -- test-api -s BTC`
8. ✓ Test DB: `npm start -- db-test`
9. ✓ Start daemon: `npm run daemon`
10. ✓ Verify status: `npm run daemon-status`

**Production Best Practices:**
- Use `NODE_ENV=production` in `.env`
- Set `LOG_LEVEL=info` (not debug)
- Configure log rotation appropriately
- Set up database backups
- Monitor disk space for logs
- Review PM2 logs regularly
- Set up alerting for daemon failures

## Quick Reference

### Most Common Commands
```bash
npm run daemon          # Start collector daemon
npm run daemon-status   # Check if running
npm run daemon-logs     # View live logs
npm start -- status     # Health check
npm start -- logs -l 50 # Recent collection logs
npm start -- data -s BTC -l 10  # View data
```

### Most Common Issues
1. Database connection → Check `.env` credentials
2. API timeout → Check Bithumb API status
3. Daemon not starting → Check logs/pm2-error.log
4. Missing data → Review collection_logs table

### Important File Locations
- Config: `.env` (create from `.env.example`)
- Database: `src/database/schema.sql`
- API client: `src/api/bithumb.js`
- Main service: `src/services/collector.js`
- Logs: `logs/` directory

---

**For additional help:** See README.md for user documentation or review source code comments.
