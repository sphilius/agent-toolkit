# PayPal Agent Toolkit - Project Documentation

**Last Updated**: November 16, 2025
**Current Branch**: `claude/add-project-documentation-01PTG6476kZG6Xu4AqNXYBbU`
**Repository Status**: Production-ready with documentation improvements in progress

---

## Executive Summary

The **PayPal Agent Toolkit** is a comprehensive, multi-language SDK (TypeScript/Python) that enables AI agents and LLMs to interact with PayPal APIs through function calling. It provides pre-built, well-documented tools across multiple frameworks including OpenAI Agent SDK, LangChain, CrewAI, Vercel AI SDK, and Model Context Protocol (MCP).

**Key Stats:**
- **30+ API tools** across invoices, payments, disputes, shipments, products, subscriptions, and reporting
- **4 language implementations**: TypeScript (primary), Python (secondary), MCP CLI (Node.js)
- **5 framework integrations**: OpenAI, LangChain, CrewAI, Vercel AI SDK, MCP
- **2,592 lines** of TypeScript source code
- **3,449 lines** of Python source code
- **Production-ready** but lacking automated testing and CI/CD pipelines

---

## Project Purpose

Enable AI agents to safely and effectively integrate with PayPal's payment processing ecosystem by:

1. **Abstracting API complexity**: Wrapping PayPal REST API with a simple, function-calling interface
2. **Framework agnostic**: Supporting multiple AI frameworks with consistent tool definitions
3. **Type-safe**: Using Zod schemas for runtime validation of all parameters
4. **Developer friendly**: Comprehensive documentation, examples, and logging for debugging
5. **Flexible configuration**: Selective tool enabling per deployment scenario
6. **Cross-platform**: Supporting both Node.js and Python environments

---

## Repository Structure

```
agent-toolkit/ (monorepo)
├── typescript/                          # Main TypeScript implementation (v1.3.3)
│   ├── src/
│   │   ├── ai-sdk/                    # Vercel AI SDK integration
│   │   │   ├── toolkit.ts             # Main PayPalAgentToolkit class
│   │   │   └── workflows.ts           # Workflows: generateOrder, getDisputeDetails
│   │   ├── modelcontextprotocol/      # MCP server implementation
│   │   │   └── index.ts               # MCP resource/tool management
│   │   └── shared/                    # Core business logic
│   │       ├── functions.ts           # 967 LOC - PayPal API implementations
│   │       ├── tools.ts               # 372 LOC - Tool definitions with Zod
│   │       ├── parameters.ts          # 346 LOC - Input parameter schemas
│   │       ├── prompts.ts             # 217 LOC - Tool descriptions
│   │       └── auth.ts                # PayPal authentication setup
│   ├── examples/ai-sdk/               # Usage examples for Vercel AI SDK
│   ├── package.json                   # Dependencies, scripts, exports
│   └── tsup.config.ts                 # Build config (ESM + CJS dual output)
│
├── python/                              # Python implementation (v1.3.0)
│   ├── paypal_agent_toolkit/
│   │   ├── openai/                    # OpenAI Agent & Assistants API
│   │   │   └── toolkit.py
│   │   ├── langchain/                 # LangChain agent integration
│   │   │   └── toolkit.py
│   │   ├── crewai/                    # CrewAI multi-agent framework
│   │   │   └── toolkit.py
│   │   └── shared/                    # Core utilities
│   │       ├── tools.py               # Tool handler implementations
│   │       └── utils.py
│   ├── examples/                      # Framework-specific examples
│   ├── pyproject.toml                 # Python packaging config (3.11+)
│   └── requirements.txt
│
├── modelcontextprotocol/              # Standalone MCP CLI tool (v0.3.3)
│   ├── src/
│   │   └── index.ts                   # MCP server entry point
│   ├── package.json
│   ├── jest.config.ts
│   └── scripts/
│
├── README.md                          # Main user documentation (10.7KB)
├── PROMPTS.md                         # Detailed tool prompts for LLMs (9KB)
├── CLAUDE.md                          # This file - internal documentation
├── LICENSE                            # ISC License
└── .env.sample                        # Configuration template

```

---

## Technology Stack

### TypeScript/JavaScript
- **Runtime**: Node.js 18+ (tested with 22.10.5)
- **Language**: TypeScript 5.7.2
- **Bundler**: tsup 8.3.6 (dual ESM/CJS output)
- **HTTP Client**: axios 1.8.4
- **Validation**: Zod 3.24.2 (runtime schema validation)
- **AI Integration**: Vercel AI SDK 4.0.23, MCP SDK 1.6.1
- **Official SDK**: @paypal/paypal-server-sdk 1.0.0
- **Utilities**: lodash 4.17.21, mathjs 14.0.1, debug 4.4.0

### Python
- **Language**: Python 3.11+
- **OpenAI**: openai-agents 0.0.2
- **LangChain**: langchain 0.3.23
- **CrewAI**: crewai-tools 0.13.2
- **HTTP**: httpx ≥0.26.0, requests ≥2.31.0
- **Validation**: pydantic ≥2.10
- **Config**: python-dotenv ≥1.0.1

### Build & Test
- **Testing**: Jest 29.7.0 (configured but no tests implemented)
- **TypeScript Compiler**: typescript 5.7.2
- **Runtime Execution**: tsx, ts-node

---

## What's Been Done

### Core Infrastructure (Completed ✅)
- ✅ Multi-language SDK architecture (TypeScript + Python)
- ✅ Tool definition system with Zod schema validation
- ✅ Unified PayPal API wrapper (`shared/functions.ts`)
- ✅ Configuration system with selective tool enabling
- ✅ Error handling and debugging with `debug` module
- ✅ Dual-output build system (ESM + CommonJS)

### Framework Integrations (Completed ✅)
- ✅ **Vercel AI SDK**: Full integration with AI SDK tools format
- ✅ **OpenAI Agent SDK**: Tool definitions for OpenAI agents
- ✅ **OpenAI Assistants**: Function format for Assistants API
- ✅ **LangChain**: LangChain-compatible tool wrappers
- ✅ **CrewAI**: CrewAI agent tool integration
- ✅ **Model Context Protocol**: MCP server implementation (stdio transport)

### API Tool Coverage (Completed ✅)
**Invoices (7 tools)**
- create_invoice, list_invoices, get_invoice
- send_invoice, send_invoice_reminder, cancel_sent_invoice
- generate_invoice_qr_code

**Orders & Payments (3 tools)**
- create_order, get_order, pay_order

**Dispute Management (3 tools)**
- list_disputes, get_dispute, accept_dispute_claim

**Shipment Tracking (2 tools)**
- create_shipment_tracking, get_shipment_tracking

**Catalog Management (4 tools)**
- create_product, list_products, show_product_details, update_product

**Subscription Management (6 tools)**
- create_subscription_plan, list_subscription_plans, show_subscription_plan_details
- create_subscription, show_subscription_details, cancel_subscription

**Reporting (1 tool)**
- list_transactions

### Advanced Features (Completed ✅)
- ✅ **Workflows**: generateOrder, getDisputeDetails (for Vercel AI SDK)
- ✅ **Flexible Configuration**: Per-action tool enabling
- ✅ **Schema Validation**: Runtime validation with Zod
- ✅ **Comprehensive Documentation**: README, PROMPTS.md, examples

---

## What's Worked Well

### Strengths ✨

1. **Architecture**
   - Clean separation of concerns: functions → tools → framework integrations
   - Reusable `shared/` modules across all implementations
   - Consistent error handling patterns

2. **Developer Experience**
   - Well-documented tools with detailed prompts in PROMPTS.md
   - Type-safe parameter definitions with Zod
   - Framework-agnostic core allows multi-language support
   - Example code for each framework

3. **Code Quality**
   - Mature, production-ready implementation
   - Comprehensive tool coverage (30+ tools)
   - Consistent naming conventions
   - Good separation between API calls and framework integration

4. **Framework Support**
   - Successfully supports 5+ different AI frameworks
   - Maintains compatibility across versions
   - Clean API for both TypeScript and Python

5. **Documentation**
   - Detailed README with setup instructions
   - PROMPTS.md with tool descriptions and examples
   - MCP setup guide for Claude Desktop integration
   - Inline code comments for complex logic

---

## What Hasn't Worked / Known Issues

### Critical Gaps ❌

1. **No Automated Testing**
   - Jest configured but no test files exist
   - No unit tests for tool implementations
   - No integration tests with PayPal APIs
   - No CI/CD pipeline to catch regressions
   - **Impact**: Risk of undetected bugs, especially with API changes

2. **No CI/CD Pipeline**
   - No `.github/workflows/` directory
   - No automated PR validation
   - No automated release process
   - Manual version bumping and publishing
   - **Impact**: Slow release cycle, inconsistent quality gates

3. **Token Management**
   - MCP relies on pre-obtained access tokens
   - No built-in token refresh logic
   - Token expiration (3-8 hours sandbox, 8 hours production) not handled
   - **Impact**: Long-running sessions may fail without token refresh

4. **Limited Error Recovery**
   - No retry logic for transient failures
   - No rate limit handling
   - No backoff strategies
   - **Impact**: Unreliable in production with network issues

5. **Documentation Gaps**
   - No architecture/design documentation
   - Limited troubleshooting guide
   - Python examples lack inline documentation
   - No API reference beyond PROMPTS.md
   - No explanation of tool filtering/configuration system

6. **No Caching**
   - Repeated API calls not cached
   - No optimization for frequently accessed data
   - **Impact**: Slower response times and unnecessary API quota usage

### Minor Issues ⚠️

1. **Configuration Clarity**
   - Configuration object properties not fully documented
   - No validation that required context fields are provided
   - Unclear when to use which configuration option

2. **Error Messages**
   - Generic error messages could be more descriptive
   - Stack traces may not provide enough context
   - No error code documentation

3. **Python Package Distribution**
   - Slower to update than TypeScript
   - Examples less comprehensive than TypeScript
   - Some TypeScript features not yet ported

4. **MCP Tool Selection**
   - Only supports `--tools=all` currently
   - No selective tool filtering like TypeScript version
   - No way to limit available tools via CLI

---

## What's Next to Do

### High Priority (Blocking Issues) 🔴

1. **Implement Automated Testing** (2-3 days)
   - [ ] Write unit tests for all tool handlers
   - [ ] Create integration tests with PayPal Sandbox API
   - [ ] Set up test fixtures and mocks
   - [ ] Target: >80% code coverage
   - **Files**: `/typescript/src/**/*.test.ts`, `/python/**/*_test.py`

2. **Set Up CI/CD Pipeline** (1-2 days)
   - [ ] Create GitHub Actions workflow for PR validation
   - [ ] Automated testing on all commits
   - [ ] Build verification (TypeScript build, Python packaging)
   - [ ] Automated version bumping and releases
   - **Files**: `.github/workflows/test.yml`, `.github/workflows/release.yml`

3. **Implement Token Refresh** (1 day)
   - [ ] Add token refresh logic to MCP server
   - [ ] Handle token expiration gracefully
   - [ ] Implement refresh token flow if available
   - [ ] Add token validation before requests
   - **Files**: `typescript/src/shared/auth.ts`

### Medium Priority (Feature Improvements) 🟡

4. **Enhanced Error Handling** (1-2 days)
   - [ ] Implement retry logic with exponential backoff
   - [ ] Add rate limit detection and handling
   - [ ] Create error code documentation
   - [ ] Improve error messages with actionable guidance
   - **Files**: `typescript/src/shared/error-handler.ts`, `python/shared/errors.py`

5. **Add Response Caching** (1 day)
   - [ ] Implement optional caching layer
   - [ ] Cache frequently accessed data (invoices, products, etc.)
   - [ ] Add cache invalidation strategies
   - [ ] Make caching configurable per deployment
   - **Files**: `typescript/src/shared/cache.ts`

6. **Documentation Improvements** (1-2 days)
   - [ ] Write architecture/design documentation
   - [ ] Create API reference from tool definitions
   - [ ] Add troubleshooting guide
   - [ ] Improve Python example documentation
   - [ ] Document configuration options thoroughly
   - **Files**: `ARCHITECTURE.md`, `TROUBLESHOOTING.md`, example comments

7. **MCP Tool Selection** (1 day)
   - [ ] Add `--include-tools` and `--exclude-tools` CLI options
   - [ ] Implement tool filtering in MCP server
   - [ ] Match TypeScript configuration flexibility
   - **Files**: `modelcontextprotocol/src/index.ts`

### Low Priority (Enhancements) 🟢

8. **Performance Optimization**
   - [ ] Profile API call latencies
   - [ ] Implement connection pooling for HTTP clients
   - [ ] Add batch operation support where applicable
   - [ ] Optimize Zod schema validation

9. **Extended Framework Support**
   - [ ] Add support for additional AI frameworks (Anthropic SDK, etc.)
   - [ ] Consider REST API exposures
   - [ ] Add support for more payment gateways

10. **Developer Experience**
    - [ ] Add debugging CLI tool
    - [ ] Create interactive setup wizard
    - [ ] Add pre-built integration templates
    - [ ] Improve TypeScript type inference

---

## Current Development Status

### Active Branch
**Branch Name**: `claude/add-project-documentation-01PTG6476kZG6Xu4AqNXYBbU`

**Purpose**: Adding comprehensive project documentation (README enhancements, CLAUDE.md, architecture docs)

**Status**: In progress - Clean working directory, ready for documentation updates

### Recent Activity
- Last 5 commits focused on package.json updates and environment fixes
- PR #41 ("Update tools") merged recently with tool enhancements
- Feature branch created for documentation improvements

---

## How to Get Started

### Quick Setup

```bash
# TypeScript
npm install @paypal/agent-toolkit
export PAYPAL_CLIENT_ID="your-client-id"
export PAYPAL_CLIENT_SECRET="your-client-secret"

# Python
pip install paypal-agent-toolkit
export PAYPAL_CLIENT_ID="your-client-id"
export PAYPAL_CLIENT_SECRET="your-client-secret"

# MCP (Node.js)
npx @paypal/mcp --tools=all
```

### Development Setup

```bash
# Clone and install dependencies
cd agent-toolkit/typescript
npm install
npm run build

# Run examples
npm run build
node dist/ai-sdk/examples/order.js

# Run tests (once implemented)
npm test
```

### Key Files to Understand

**Start Here:**
1. `README.md` - User-facing documentation
2. `PROMPTS.md` - Tool descriptions and schemas
3. `typescript/src/shared/tools.ts` - Tool definitions
4. `typescript/src/shared/functions.ts` - API implementations

**For Framework Integration:**
- `typescript/src/ai-sdk/toolkit.ts` - Vercel AI SDK integration
- `python/paypal_agent_toolkit/langchain/toolkit.py` - LangChain integration
- `typescript/src/modelcontextprotocol/index.ts` - MCP server

---

## Development Guidelines

### Making Changes

1. **Create Feature Branch**
   ```bash
   git checkout -b claude/feature-name-SESSION_ID
   ```

2. **Make Changes**
   - Follow existing code patterns
   - Update relevant test files (once tests are added)
   - Update PROMPTS.md if tool schemas change
   - Keep both TypeScript and Python in sync

3. **Build & Test**
   ```bash
   npm run build              # TypeScript
   npm test                   # Run tests (future)
   ```

4. **Commit & Push**
   ```bash
   git add .
   git commit -m "Clear description of changes"
   git push -u origin claude/feature-name-SESSION_ID
   ```

### Code Style
- TypeScript: 2-space indentation, consistent naming
- Python: PEP 8 style guide
- Use Zod for validation schemas
- Keep functions focused and testable
- Add JSDoc/docstring comments for complex logic

### Testing Strategy (Once Implemented)
- Unit tests for individual tool functions
- Integration tests with PayPal Sandbox API
- Test both success and error cases
- Mock external dependencies

---

## Version History

| Version | Date | Notable Changes |
|---------|------|-----------------|
| 1.3.3 | 2025-05-25 | Package updates |
| 1.3.2 | 2025-05-24 | Environment fixes |
| 1.3.1 | 2025-05-23 | Tool updates (PR #41) |
| 1.3.0 | 2025-05-08 | Python toolkit updates |
| 1.2.x | 2025-04-28 | Documentation improvements |
| 1.0.0 | Early 2025 | Initial release |

---

## Contact & Support

### For Issues
- Check PROMPTS.md for tool usage details
- Review examples in `/typescript/examples/` and `/python/examples/`
- Enable debug logging: `DEBUG=agent-toolkit:*`
- Check PayPal API documentation: https://developer.paypal.com/

### For Contributing
- Follow development guidelines above
- Ensure tests pass before submitting PR
- Update documentation for any API changes
- Keep version bumping consistent across packages

---

## License

ISC License - See LICENSE file for details

---

## Disclaimer

*AI-generated content may be inaccurate or incomplete. Users are responsible for independently verifying any information before relying on it. PayPal makes no guarantees regarding output accuracy and is not liable for any decisions, actions, or consequences resulting from its use.*
