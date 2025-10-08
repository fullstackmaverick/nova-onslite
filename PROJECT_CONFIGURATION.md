# Project Configuration Documentation

## Project Overview

**Serverless Nova Sonic Chat App** - A serverless real-time voice chat application using AWS Nova Sonic, deployed with AWS CDK and Next.js.

## Architecture Components

### 1. Infrastructure (CDK)

**Location:** `/cdk`

#### Stack Configuration (`cdk/bin/cdk.ts`)
- **Stack Name:** `ServerlessNovaSonicChatStack`
- **Default Region:** Inherits from `CDK_DEFAULT_REGION` environment variable
- **Bedrock Region:** `us-east-1` (configurable)
- **Email Domain Restrictions:** Optional (commented out by default)

#### Core Constructs

**Database Construct** (`cdk/lib/constructs/database.ts`)
- **Service:** DynamoDB TableV2
- **Billing:** On-Demand
- **Partition Key:** `PK` (String)
- **Sort Key:** `SK` (String)
- **TTL Attribute:** `TTL`
- **Indexes:**
  - LSI1: Sort key `LSI1` (String)
  - GSI1: Partition key `GSI1PK`, Sort key `GSI1SK`
- **Removal Policy:** DESTROY

**Auth Construct** (`cdk/lib/constructs/auth/index.ts`)
- **Service:** Amazon Cognito
- **User Pool Configuration:**
  - Sign-in: Email only (no username)
  - Password Policy: Min 8 chars, requires uppercase, symbols, digits
  - Self Sign-up: Enabled by default
  - Token Validity: 1 day
- **Auth Flows:** User Password, User SRP
- **OAuth:** Authorization Code Grant
- **Domain:** Auto-generated prefix or custom domain
- **Managed Login:** Newer version enabled
- **Pre-signup Lambda:** Email domain validation

**Event Bus Construct** (`cdk/lib/constructs/event-bus/index.ts`)
- **Service:** AWS AppSync Events API
- **Authorization:**
  - IAM
  - Cognito User Pool
- **Default Channel:** `event-bus`
- **Purpose:** Real-time bidirectional communication

**Agent Construct** (`cdk/lib/constructs/agent.ts`)
- **Service:** Lambda (Docker)
- **Platform:** Linux ARM64
- **Memory:** 512 MB
- **Ephemeral Storage:** 512 MB
- **Timeout:** 15 minutes
- **Architecture:** ARM64
- **Dockerfile:** `app/job.Dockerfile`
- **Handler:** `agent.handler`
- **Permissions:**
  - DynamoDB Read/Write
  - AppSync Connect, Publish, Subscribe
  - Bedrock InvokeModel

**Service Construct** (`cdk/lib/constructs/service.ts`)
- **Service:** Lambda (Docker) + API Gateway HTTP API
- **Platform:** Linux AMD64
- **Memory:** 1769 MB
- **Timeout:** 29 seconds
- **Architecture:** X86_64
- **Dockerfile:** `app/Dockerfile`
- **Build Tool:** `deploy-time-build` (ContainerImageBuild)
- **API Gateway:** HTTP API with optional custom domain
- **Access Logging:** CloudWatch Logs enabled
- **Permissions:**
  - DynamoDB Read/Write
  - Lambda Invoke (Agent)

#### CDK Dependencies (`cdk/package.json`)
```json
{
  "aws-cdk-lib": "2.202.0",
  "cdk-nag": "^2.37.3",
  "constructs": "^10.0.0",
  "deploy-time-build": "^0.3.36"
}
```

#### TypeScript Configuration (`cdk/tsconfig.json`)
- **Target:** ES2022
- **Module:** NodeNext
- **Module Resolution:** NodeNext
- **Strict Mode:** Enabled
- **Experimental Decorators:** Enabled

---

### 2. Application (Next.js)

**Location:** `/app`

#### Framework Configuration

**Next.js Config** (`app/next.config.ts`)
- **Output:** Standalone
- **ESLint:** Ignored during builds
- **TypeScript:** Build errors can be skipped via `SKIP_TS_BUILD`
- **Experimental Features:**
  - Webpack Build Worker
  - Parallel Server Build Traces
  - Parallel Server Compiles
  - Server Actions with allowed origins

**TypeScript Config** (`app/tsconfig.json`)
- **Target:** ES2017
- **Module:** ESNext
- **Module Resolution:** Bundler
- **JSX:** Preserve
- **Strict Mode:** Enabled
- **Path Alias:** `@/*` → `./src/*`

#### Application Structure

```
app/src/
├── app/                    # Next.js App Router
│   ├── (root)/            # Root layout group
│   ├── [sessionId]/       # Dynamic session routes
│   ├── api/               # API routes
│   ├── auth-callback/     # OAuth callback
│   ├── sign-in/           # Sign-in page
│   ├── layout.tsx         # Root layout
│   └── globals.css        # Global styles
├── agent/                 # Nova Sonic agent logic
│   ├── tools/             # MCP tools
│   ├── events.ts          # Event handling
│   ├── nova-stream.ts     # Streaming logic
│   ├── voices.ts          # Voice configurations
│   └── index.ts           # Main agent
├── common/                # Shared utilities
│   ├── dynamodb/          # DynamoDB entities
│   ├── events.ts          # Event schemas
│   ├── messageRepository.ts
│   ├── sessionRepository.ts
│   └── schemas.ts         # Zod schemas
├── components/            # React components
│   ├── ui/                # shadcn/ui components
│   ├── conversation-list.tsx
│   └── messages.tsx
├── lambda/                # Lambda handlers
│   └── agent.ts           # Agent Lambda entry
├── lib/                   # Utilities
│   ├── amplifyServerUtils.ts
│   ├── auth.ts
│   ├── safe-action.ts
│   └── utils.ts
└── middleware.ts          # Next.js middleware
```

#### Key Dependencies (`app/package.json`)

**AWS Services:**
- `@aws-amplify/adapter-nextjs`: ^1.6.6
- `@aws-sdk/client-bedrock-runtime`: ^3.744.0
- `@aws-sdk/client-dynamodb`: ^3.744.0
- `@aws-sdk/client-lambda`: ^3.848.0
- `aws-amplify`: ^6.12.3

**MCP Support:**
- `@modelcontextprotocol/sdk`: ^1.18.2

**UI Framework:**
- `next`: 15.5.2
- `react`: ^19.0.0
- `react-dom`: ^19.0.0
- `@radix-ui/*`: Various components
- `tailwindcss`: ^4
- `lucide-react`: ^0.525.0

**Data Management:**
- `electrodb`: ^2.15.1
- `zod`: ^4.0.0

**Other:**
- `ws`: ^8.18.0 (WebSocket)
- `next-safe-action`: ^8.0.8
- `sonner`: ^2.0.7 (Toast notifications)

#### Environment Variables

**Required Variables** (`.env.local.example`):

**Client-side (NEXT_PUBLIC_):**
- `NEXT_PUBLIC_EVENT_API_ENDPOINT`: AppSync Events endpoint
- `NEXT_PUBLIC_EVENT_BUS_NAMESPACE`: Event bus namespace (default: `event-bus`)
- `NEXT_PUBLIC_AWS_REGION`: AWS region

**Server-side:**
- `TABLE_NAME`: DynamoDB table name
- `AMPLIFY_APP_ORIGIN`: Application origin URL
- `NOVA_SONIC_LAMBDA_FUNCTION_NAME`: Agent Lambda function name
- `COGNITO_DOMAIN`: Cognito domain
- `USER_POOL_CLIENT_ID`: Cognito client ID
- `USER_POOL_ID`: Cognito user pool ID
- `EVENT_API_ENDPOINT`: AppSync Events endpoint
- `EVENT_BUS_NAMESPACE`: Event bus namespace

**Build-time:**
- `SKIP_TS_BUILD`: Skip TypeScript build errors (optional)
- `ALLOWED_ORIGIN_HOST`: Allowed origin for server actions

#### Docker Configuration

**Main Dockerfile** (`app/Dockerfile`)
- Base: Node.js
- Purpose: Next.js web application
- Output: Standalone build

**Job Dockerfile** (`app/job.Dockerfile`)
- Base: Node.js
- Purpose: Lambda agent handler
- Entry: `agent.handler`

**Docker Ignore** (`app/.dockerignore`)
- Excludes: node_modules, .next, .git, etc.

#### Audio Processing

**Worklet Files** (`app/public/`)
- `AudioPlayerProcessor.worklet.js`: Audio playback processing
- `AudioRecorderProcessor.worklet.js`: Audio recording processing

---

### 3. Agent Configuration

**Location:** `/app/src/agent`

#### Nova Sonic Configuration

**Voice Options** (`agent/voices.ts`)
- Supports multiple voice types
- English voices: 3 options
- Additional languages: French, Spanish, German (planned)

**Streaming** (`agent/nova-stream.ts`)
- Handles bidirectional streaming with Nova Sonic
- Manages audio input/output
- Implements conversation flow

**Event Handling** (`agent/events.ts`)
- AppSync Events integration
- Real-time message publishing
- Session state management

#### MCP (Model Context Protocol) Support

**Configuration:**
- Supports `uvx` and `npx` executable MCP servers
- Synchronous tool execution
- Example config:
```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    },
    "DeepWiki": {
      "url": "https://mcp.deepwiki.com/sse",
      "enabled": false
    }
  }
}
```

**Resource Requirements:**
- Lambda Memory: 256MB (default, adjustable in `agent.ts`)
- Ephemeral Storage: 512MB (default, adjustable in `agent.ts`)

---

### 4. Deployment Configuration

#### Prerequisites
- Node.js v20+
- AWS CLI v2
- Docker
- AWS IAM permissions (Administrator equivalent)
- Internet connectivity

#### CDK Bootstrap
```bash
cd cdk
npm ci
npx cdk bootstrap
```

#### Deployment
```bash
cd cdk
npx cdk deploy
```

**Deployment Time:** ~5 minutes

#### Bedrock Model Access
- **Required:** Enable Nova Sonic model in Amazon Bedrock
- **Region:** Must match `bedrockRegion` (default: us-east-1)
- **Console:** https://console.aws.amazon.com/bedrock/home#/modelaccess

#### Stack Outputs
- `AgentHandlerFunctionName`: Lambda function name
- `ServiceApiEndpoint`: API Gateway endpoint URL
- `TableName`: DynamoDB table name
- `UserPoolId`: Cognito user pool ID
- `UserPoolClientId`: Cognito client ID
- `UserPoolDomain`: Cognito domain
- `EventBusEndpoint`: AppSync Events endpoint

---

### 5. Development Configuration

#### Local Development

**Start Development Server:**
```bash
cd app
npm install
npm run dev
```

**Port:** 3005
**URL:** http://localhost:3005

#### Scripts

**CDK Scripts:**
- `npm run build`: Compile TypeScript
- `npm run format`: Format code with Prettier
- `npm run format:check`: Check code formatting
- `npm run test`: Run Jest tests
- `npm run cdk`: Run CDK CLI

**App Scripts:**
- `npm run dev`: Start dev server with Turbopack
- `npm run build`: Build Next.js app
- `npm run start`: Start production server
- `npm run lint`: Run ESLint
- `npm run format`: Format code
- `npm run format:check`: Check formatting

#### Code Quality

**Prettier Configuration** (`.prettierrc`)
```json
{
  "printWidth": 120,
  "singleQuote": true,
  "trailingComma": "es5"
}
```

**ESLint:** Next.js default configuration with custom rules

---

### 6. Security Configuration

#### Authentication
- **Provider:** Amazon Cognito
- **Flow:** OAuth 2.0 Authorization Code Grant
- **Session:** JWT tokens (1 day validity)
- **Sign-up:** Optional email domain restrictions

#### Authorization
- **API Gateway:** Cognito JWT validation
- **AppSync Events:** IAM + Cognito User Pool
- **Lambda:** IAM roles with least privilege

#### Data Protection
- **DynamoDB:** Encryption at rest (default)
- **API Gateway:** HTTPS only
- **Cognito:** Secure password policy

---

### 7. Cost Optimization

**Per 10-minute session (USD):**
- Bedrock Nova Sonic: ~$0.037
- AppSync Events: ~$0.0025
- Lambda: ~$0.004
- API Gateway: ~$0.00001
- DynamoDB: ~$0.00004
- **Total:** ~$0.044/session

**Cost Efficiency:**
- Real-time communication: $0.00045/minute
- ~1/9th cost of LiveKit Cloud

---

### 8. Cleanup

**Delete Resources:**
```bash
cd cdk
npx cdk destroy --all
```

---

## Configuration Checklist

- [ ] Node.js v20+ installed
- [ ] AWS CLI v2 configured
- [ ] Docker installed and running
- [ ] AWS credentials configured
- [ ] CDK bootstrapped in target region
- [ ] Nova Sonic model enabled in Bedrock
- [ ] Environment variables configured
- [ ] Email domain restrictions set (optional)
- [ ] Custom domain configured (optional)

---

## Key Configuration Files

| File | Purpose |
|------|---------|
| `cdk/bin/cdk.ts` | CDK app entry point, stack configuration |
| `cdk/lib/cdk-stack.ts` | Main stack definition |
| `cdk/lib/constructs/*` | Infrastructure constructs |
| `app/next.config.ts` | Next.js configuration |
| `app/.env.local.example` | Environment variable template |
| `app/src/agent/index.ts` | Agent main logic |
| `app/src/middleware.ts` | Next.js middleware (auth) |
| `app/package.json` | App dependencies |
| `cdk/package.json` | CDK dependencies |

---

## Troubleshooting

**Common Issues:**

1. **CDK Bootstrap Failed**
   - Ensure AWS credentials are valid
   - Check IAM permissions

2. **Deployment Timeout**
   - Check Docker daemon is running
   - Verify internet connectivity

3. **Nova Sonic Not Available**
   - Enable model in Bedrock console
   - Check region matches `bedrockRegion`

4. **Authentication Errors**
   - Verify Cognito callback URLs
   - Check environment variables

5. **MCP Resource Limits**
   - Increase Lambda memory in `agent.ts`
   - Increase ephemeral storage if needed

---

## Version Information

- **CDK Version:** 2.202.0
- **Next.js Version:** 15.5.2
- **React Version:** 19.0.0
- **Node.js Target:** v20+
- **TypeScript:** ~5.6.3 (CDK), ^5 (App)

---

## License

MIT-0 License

## Acknowledgements

Inspired by [Generative AI Use Cases (GenU)](https://github.com/aws-samples/generative-ai-use-cases)
