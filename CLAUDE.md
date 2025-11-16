# CLAUDE.md - AI Assistant Guide for Kibana Development

**Version:** 1.0
**Last Updated:** 2025-11-16
**Target Audience:** AI Assistants (Claude, GPT, etc.) working with this codebase
**Repository:** elastic/kibana v5.6.16 (5.6 branch)

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Repository Overview](#repository-overview)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflows](#development-workflows)
5. [Architecture Patterns](#architecture-patterns)
6. [Key Conventions](#key-conventions)
7. [Testing Strategy](#testing-strategy)
8. [Common Tasks](#common-tasks)
9. [Gotchas & Pitfalls](#gotchas--pitfalls)
10. [File Location Guide](#file-location-guide)

---

## Quick Start

### Essential Context

**What is this?** Kibana 5.6.16 - A browser-based analytics dashboard for Elasticsearch

**Tech Stack:**
- Node.js 6.17.0 (EOL but expected for this branch)
- Server: Hapi.js 14.2.0
- Frontend: AngularJS 1.4.7 → React 15.4.2 (transitioning)
- Build: Grunt + Webpack
- Testing: Mocha + Jest + Karma

**Architecture:** Plugin-based monolith with 15+ core plugins

### Before Making Changes

1. **Always read** the relevant files first
2. **Check** existing style guides in `style_guides/`
3. **Run tests** before and after changes
4. **Follow** existing code patterns in nearby files
5. **Update** tests when modifying functionality

### First Commands to Run

```bash
# Verify environment
cat .node-version          # Should be 6.17.0
npm --version              # Should be 3.10.10

# Setup (first time)
npm install
npm run elasticsearch      # Requires Java in PATH
node scripts/makelogs      # Optional: sample data

# Development
npm run dev                # Start dev server (no SSL)
npm run test:quick         # Run fast unit tests
node scripts/eslint        # Check code style
```

---

## Repository Overview

### Purpose

Kibana is part of the Elastic Stack, providing:
- **Visualizations**: Charts, graphs, maps, time-series
- **Discover**: Search and explore Elasticsearch data
- **Dashboards**: Combine visualizations into interactive dashboards
- **Management**: Index patterns, saved objects, settings
- **Dev Tools**: Console for Elasticsearch queries

### Branch Context

- **Current Branch:** `5.6` (maintenance/patch releases)
- **Version:** 5.6.16 (stable, production-ready)
- **Status:** Active maintenance, but 5.x is legacy
- **Newer Versions:** Users should migrate to 6.x, 7.x, or 8.x

### Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| hapi | 14.2.0 | Server framework |
| angular | 1.4.7 | Legacy UI framework |
| react | 15.4.2 | Modern UI components |
| redux | 3.0.0 | State management |
| d3 | 3.5.6 | Visualization library |
| elasticsearch | 13.0.1 | ES client |
| webpack | custom fork | Module bundler |
| grunt | 1.0.1 | Task runner |

---

## Codebase Structure

### Top-Level Layout

```
kibana/
├── bin/                       # Entry point scripts
│   ├── kibana                 # Unix/Linux/macOS executable
│   └── kibana.bat             # Windows executable
│
├── config/                    # Configuration
│   ├── kibana.yml             # Default config (checked in)
│   └── kibana.dev.yml         # Dev overrides (gitignored)
│
├── docs/                      # AsciiDoc documentation
│   ├── CHANGELOG.asciidoc
│   └── [feature docs]
│
├── packages/                  # Shared packages
│   └── eslint-config-kibana/  # ESLint rules
│
├── plugins/                   # External plugin directory
│   └── [user plugins]         # Custom 3rd party plugins
│
├── src/                       # MAIN SOURCE CODE
│   ├── cli/                   # CLI argument parsing
│   ├── core_plugins/          # 15+ bundled plugins
│   ├── optimize/              # Webpack bundling
│   ├── server/                # Hapi.js server
│   ├── ui/                    # Client-side framework
│   └── [utils, dev, test]
│
├── style_guides/              # CRITICAL: Read these first
│   ├── architecture.md
│   ├── js_style_guide.md
│   ├── angular_style_guide.md
│   └── api_style_guide.md
│
├── tasks/                     # Grunt task definitions
│   └── config/                # Task configurations
│
├── test/                      # Integration & functional tests
│   ├── functional/            # Browser automation
│   └── api_integration/       # API tests
│
├── ui_framework/              # Kibana UI (KUI) components
│   ├── components/            # React components
│   ├── services/              # Utilities
│   └── doc_site/              # Component docs
│
└── [Config files]             # .eslintrc, package.json, etc.
```

### Core Directories Deep Dive

#### `src/server/` - Server-Side Code

```
src/server/
├── config/                    # Configuration system
│   ├── schema.js              # Joi validation schema
│   └── config.js              # Config loading/parsing
│
├── http/                      # HTTP server setup
│   ├── setup_connection.js    # Hapi server config
│   └── index.js               # HTTP subsystem
│
├── logging/                   # Bunyan-based logging
│   └── [log configuration]
│
├── plugins/                   # Plugin infrastructure
│   ├── scan/                  # Plugin discovery
│   ├── lib/                   # Plugin utilities
│   └── index.js               # Plugin loader
│
├── saved_objects/             # Persistence layer
│   └── client/                # SavedObject API
│
├── status/                    # Health checks
│   └── [status monitoring]
│
└── index_patterns/            # Index pattern management
    └── service/
```

**Key Patterns:**
- Hapi plugins use `register()` function
- Mixins pattern for server initialization
- Dependency injection through `server` object

#### `src/ui/` - Client-Side Framework

```
src/ui/
├── public/                    # Browser code
│   ├── chrome/                # Top chrome (navbar, etc.)
│   ├── courier/               # Data fetching layer
│   ├── filter_manager/        # Filter state management
│   ├── state_management/      # URL state sync
│   ├── visualize/             # Visualization registry
│   ├── vislib/                # Visualization library (D3)
│   └── [many modules]
│
├── ui_exports/                # Plugin export mechanism
│   └── ui_export_types/       # Export type definitions
│
├── ui_bundles/                # Webpack bundle creation
│   └── [bundle logic]
│
└── ui_apps/                   # App registry
    └── [app management]
```

**Key Patterns:**
- Angular modules use `uiModules.get('app/name')`
- UI exports allow plugins to contribute to UI
- Chrome API for navigation and global UI

#### `src/core_plugins/` - Core Plugins

```
src/core_plugins/
├── console/                   # Dev Tools console
├── elasticsearch/             # ES cluster connection
├── kibana/                    # MAIN APP (Discover, Visualize, Dashboard)
│   ├── public/
│   │   ├── discover/          # Discover app
│   │   ├── visualize/         # Visualize editor
│   │   ├── dashboard/         # Dashboard app
│   │   └── management/        # Settings UI
│   └── server/
│       └── routes/            # API routes
│
├── timelion/                  # Time-series viz
├── metrics/                   # TSVB metrics
├── markdown_vis/              # Markdown viz type
├── table_vis/                 # Table viz type
├── region_map/                # Choropleth maps
├── status_page/               # Status monitoring UI
└── [11 more plugins]
```

**Most Modified Plugin:** `kibana` (contains Discover, Visualize, Dashboard)

---

## Development Workflows

### Making Code Changes

#### 1. Setup Development Environment

```bash
# Install correct Node version
nvm install 6.17.0
nvm use 6.17.0

# Install dependencies
npm install

# Start Elasticsearch (in separate terminal)
npm run elasticsearch
# Wait for ES to start (watch for "started" message)

# Populate with sample data (optional)
node scripts/makelogs --auth elastic:changeme
```

#### 2. Start Development Server

```bash
# Option A: Development mode (recommended)
npm run dev
# Starts on https://localhost:5601
# Hot reload enabled
# No SSL by default

# Option B: Production mode
npm start
# Full production build
# SSL enabled
# Slower reload
```

#### 3. Make Changes

**General Flow:**
1. Read existing code in the area you're modifying
2. Follow patterns used in surrounding files
3. Update or add tests for your changes
4. Run linter to check style
5. Test manually in browser
6. Run automated tests

**Example: Modifying Dashboard Plugin**

```bash
# 1. Find relevant code
cd src/core_plugins/kibana/public/dashboard/

# 2. Read existing files
cat dashboard_app.js           # Main app logic
cat dashboard_state.js         # State management
cat panel/panel_state.js       # Panel logic

# 3. Make changes to files
# (Use your editor)

# 4. Check linting
node scripts/eslint src/core_plugins/kibana/public/dashboard/

# 5. Run relevant tests
npm run test:browser -- --grep="dashboard"

# 6. Test in browser
# Visit http://localhost:5601/app/kibana#/dashboards
```

### Testing Workflow

```bash
# Quick feedback loop (unit tests only)
npm run test:quick

# Server tests
npm run test:server

# Browser tests (Karma)
npm run test:browser

# Functional tests (requires ES running)
npm run test:ui

# Full suite (takes a while)
npm test

# Test coverage report
npm run test:coverage
# Open coverage/index.html in browser
```

### Linting Workflow

```bash
# Check all files
node scripts/eslint

# Check specific directory
node scripts/eslint src/core_plugins/kibana/public/dashboard/

# Auto-fix issues
node scripts/eslint --fix

# Check before commit (automatic via husky)
npm run precommit
```

### Building for Production

```bash
# Build all artifacts
npm run build

# Output location
ls -la target/
# Will contain .tar.gz and .zip files

# Build specific OS packages
grunt build --release

# Create Docker image
grunt docker:build
```

---

## Architecture Patterns

### Plugin Architecture

Kibana uses a plugin-based architecture. **Everything is a plugin**, even core features.

#### Server-Side Plugin Structure

```javascript
// src/core_plugins/my_plugin/index.js

export default function (kibana) {
  return new kibana.Plugin({
    id: 'my_plugin',
    require: ['elasticsearch'],  // Dependencies

    config(Joi) {
      return Joi.object({
        enabled: Joi.boolean().default(true),
        // ... more config
      }).default();
    },

    init(server, options) {
      // Initialize plugin
      server.route({
        method: 'GET',
        path: '/api/my_plugin/data',
        handler: async (req, reply) => {
          // Handle request
        }
      });
    }
  });
}
```

#### Client-Side Plugin Structure

```javascript
// src/core_plugins/my_plugin/public/app.js

import { uiModules } from 'ui/modules';

const app = uiModules.get('app/my_plugin', []);

app.controller('MyPluginController', function ($scope) {
  // Controller logic
});
```

#### UI Exports System

Plugins contribute to the UI via exports:

```javascript
// index.js
uiExports: {
  app: {
    title: 'My Plugin',
    description: 'My plugin description',
    main: 'plugins/my_plugin/app',
    icon: 'plugins/my_plugin/icon.svg',
  },
  visualizations: ['plugins/my_plugin/my_vis'],
  hacks: ['plugins/my_plugin/hack'],
}
```

**Common Export Types:**
- `app` - Full application (appears in sidebar)
- `visualizations` - Visualization type
- `fieldFormats` - Field formatter
- `spyModes` - Spy panel mode
- `hacks` - Code that runs on every page
- `visTypes` - Register visualization type
- `chromeNavControls` - Top nav controls

### State Management Patterns

#### 1. Angular State (Legacy)

```javascript
// Uses $scope and $rootScope
app.controller('MyController', function ($scope) {
  $scope.myData = [];

  $scope.loadData = function () {
    // Load data
  };
});
```

#### 2. Redux State (Modern)

```javascript
// Used in newer React components
import { createStore } from 'redux';

const reducer = (state = {}, action) => {
  switch (action.type) {
    case 'UPDATE_DATA':
      return { ...state, data: action.payload };
    default:
      return state;
  }
};

const store = createStore(reducer);
```

#### 3. URL State Sync

Kibana syncs state with URL for shareable links:

```javascript
import { AppState } from 'ui/state_management/app_state';

// Create app state (syncs with URL query params)
const appState = new AppState({
  query: '',
  filters: [],
});

// Listen to changes
appState.on('save', () => {
  // State changed and saved to URL
});
```

### Data Flow Patterns

#### Courier (Data Fetching Layer)

The Courier manages data fetching from Elasticsearch:

```javascript
import { SearchSourceProvider } from 'ui/courier/data_source/search_source';

// Create search source
const searchSource = new SearchSource()
  .set('index', indexPattern)
  .set('query', queryObject)
  .set('filter', filters);

// Fetch data
searchSource.fetch().then(resp => {
  // Handle response
  const hits = resp.hits.hits;
});
```

#### SavedObject Pattern

Saved objects persist dashboards, visualizations, searches:

```javascript
import { SavedObjectLoader } from 'ui/courier/saved_object/saved_object_loader';

// Load saved object
savedObjectLoader.get(id).then(savedObject => {
  // Work with saved object
  console.log(savedObject.title);

  // Modify and save
  savedObject.title = 'New Title';
  savedObject.save();
});
```

### Visualization Architecture

#### Visualization Type Registration

```javascript
import { VisFactoryProvider } from 'ui/vis/vis_factory';
import { VisSchemasProvider } from 'ui/vis/schemas';

function MyVisProvider(Private) {
  const VisFactory = Private(VisFactoryProvider);
  const Schemas = Private(VisSchemasProvider);

  return VisFactory.createBaseVisualization({
    name: 'my_vis',
    title: 'My Visualization',
    icon: 'fa-bar-chart',
    description: 'My custom visualization',

    schemas: new Schemas([
      {
        group: 'metrics',
        name: 'metric',
        title: 'Metric',
        min: 1,
        defaults: [{ type: 'count', schema: 'metric' }]
      }
    ]),

    responseHandler: 'none',

    visualization: MyVisComponent
  });
}
```

#### Vislib (Visualization Library)

Built on D3.js, provides common chart types:

```javascript
import { vislib } from 'ui/vislib';

// Create chart
const chart = new vislib.Chart(element, {
  type: 'line',
  // ... configuration
});

// Render data
chart.render(data);
```

---

## Key Conventions

### Code Style

#### JavaScript Style

**File Organization:**
```javascript
// 1. Imports
import { Something } from 'somewhere';
import localModule from './local';

// 2. Constants
const CONSTANT_VALUE = 'value';

// 3. Main export
export default function MyFunction() {
  // Implementation
}

// 4. Named exports
export function helperFunction() {
  // Helper
}
```

**Naming Conventions:**
- `camelCase` for variables and functions
- `PascalCase` for classes and React components
- `UPPER_SNAKE_CASE` for constants
- `_privateMethod` for private methods (convention, not enforced)

**Key Rules (from .eslintrc):**
- 2 spaces for indentation (not tabs)
- Single quotes for strings
- Semicolons required
- No trailing commas in objects (ES5 mode)
- Max line length: 140 characters
- No unused variables

#### Angular Style

```javascript
import { uiModules } from 'ui/modules';

// Get or create module
const app = uiModules.get('app/myapp', [
  'ui.bootstrap',  // Dependencies
  'ngRoute'
]);

// Controllers
app.controller('MyController', function ($scope, $http, Private) {
  // Use $scope for view binding
  $scope.data = [];

  // Use Private() for DI of Kibana services
  const MyService = Private(MyServiceProvider);
});

// Directives
app.directive('myDirective', function () {
  return {
    restrict: 'E',
    template: '<div>{{data}}</div>',
    controller: function ($scope) {
      // Controller logic
    }
  };
});

// Services
app.service('myService', function ($http) {
  this.getData = function () {
    return $http.get('/api/data');
  };
});
```

#### React Style

```javascript
import React, { Component } from 'react';
import PropTypes from 'prop-types';

// Prefer ES6 classes
export class MyComponent extends Component {
  static propTypes = {
    title: PropTypes.string.isRequired,
    data: PropTypes.array,
  };

  static defaultProps = {
    data: [],
  };

  state = {
    loading: false,
  };

  componentDidMount() {
    this.loadData();
  }

  loadData = () => {
    // Use arrow functions for methods to bind 'this'
    this.setState({ loading: true });
    // ... fetch data
  };

  render() {
    const { title, data } = this.props;
    const { loading } = this.state;

    return (
      <div className="myComponent">
        <h1>{title}</h1>
        {loading ? <Spinner /> : <DataTable data={data} />}
      </div>
    );
  }
}
```

### File Naming Conventions

- **JavaScript:** `snake_case.js` or `camelCase.js` (inconsistent in codebase, follow local convention)
- **React Components:** `ComponentName.js` or `component_name.js`
- **Tests:** `file_name.test.js` or `file_name.spec.js` or `__tests__/file_name.js`
- **Styles:** `component_name.less` or `component_name.scss`
- **Templates:** `template_name.html` or `template_name.jade`

### Directory Conventions

```
feature_name/
├── index.js                    # Main export
├── feature_controller.js       # Angular controller
├── feature_directive.js        # Angular directive
├── feature_template.html       # HTML template
├── feature_styles.less         # Styles
├── __tests__/                  # Tests directory
│   ├── feature_controller.test.js
│   └── feature_directive.test.js
├── lib/                        # Utilities
│   └── helpers.js
└── README.md                   # Feature documentation
```

### Import Conventions

**Absolute Imports (via Webpack aliases):**
```javascript
import { uiModules } from 'ui/modules';
import { IndexPatternsProvider } from 'ui/index_patterns';
import { SearchSourceProvider } from 'ui/courier';
```

**Relative Imports:**
```javascript
import localHelper from './lib/helper';
import { MyComponent } from '../components/my_component';
```

**Common Import Paths:**
- `ui/` → `src/ui/public/`
- `plugins/` → Plugin directories
- `ui/registry/` → Registry utilities

### API Conventions

**Server API Routes:**
```javascript
server.route({
  method: 'GET',
  path: '/api/plugin_name/resource',
  handler: async (req, reply) => {
    try {
      const data = await fetchData();
      reply({ data });
    } catch (err) {
      reply(Boom.badRequest(err.message));
    }
  }
});
```

**URL Structure:**
- `/api/{plugin}/{resource}` - REST API endpoints
- `/app/{app_id}` - Application routes
- `/plugins/{plugin}/` - Static plugin assets

### Configuration Conventions

**Server Config (config/kibana.yml):**
```yaml
# Use dot notation for nested config
server.port: 5601
server.host: "localhost"

elasticsearch.url: "http://localhost:9200"
elasticsearch.username: "elastic"
elasticsearch.password: "changeme"
```

**Plugin Config (in plugin index.js):**
```javascript
config(Joi) {
  return Joi.object({
    enabled: Joi.boolean().default(true),
    timeout: Joi.number().default(30000),
  }).default();
}
```

---

## Testing Strategy

### Test Types

#### 1. Unit Tests (Mocha/Jest)

**Location:** `__tests__/` directories or `*.test.js` files

**Example:**
```javascript
import expect from 'expect.js';
import { myFunction } from '../my_function';

describe('myFunction', () => {
  it('should return expected value', () => {
    const result = myFunction('input');
    expect(result).to.equal('expected');
  });

  it('should handle edge cases', () => {
    expect(() => myFunction(null)).to.throwError();
  });
});
```

**Run:**
```bash
npm run test:server    # Server-side unit tests
npm run test:quick     # Fast unit tests
```

#### 2. Browser Tests (Karma)

**Location:** `public/**/__tests__/` or alongside source files

**Example:**
```javascript
import ngMock from 'ng_mock';
import expect from 'expect.js';

describe('MyController', () => {
  let $scope;
  let $controller;

  beforeEach(ngMock.module('app/myapp'));

  beforeEach(ngMock.inject(($rootScope, _$controller_) => {
    $scope = $rootScope.$new();
    $controller = _$controller_;
  }));

  it('should initialize scope', () => {
    const ctrl = $controller('MyController', { $scope });
    expect($scope.data).to.be.an('array');
  });
});
```

**Run:**
```bash
npm run test:browser           # All browser tests
npm run test:browser -- --grep="MyController"  # Specific test
```

#### 3. Functional Tests (Browser Automation)

**Location:** `test/functional/`

**Example:**
```javascript
export default function ({ getService, getPageObjects }) {
  const PageObjects = getPageObjects(['common', 'dashboard']);
  const dashboardAddPanel = getService('dashboardAddPanel');

  describe('dashboard', () => {
    before(async () => {
      await PageObjects.common.navigateToApp('dashboard');
    });

    it('should create new dashboard', async () => {
      await PageObjects.dashboard.clickNewDashboard();
      await dashboardAddPanel.clickAddNewEmbeddableLink();
      // ... more steps
    });
  });
}
```

**Run:**
```bash
node scripts/functional_test_runner
node scripts/functional_test_runner --grep="dashboard"
```

#### 4. API Integration Tests

**Location:** `test/api_integration/`

**Example:**
```javascript
export default function ({ getService }) {
  const supertest = getService('supertest');

  describe('api endpoint', () => {
    it('should return data', async () => {
      await supertest
        .get('/api/my_plugin/data')
        .expect(200)
        .then(resp => {
          expect(resp.body).to.have.property('data');
        });
    });
  });
}
```

### Test Utilities

**Mocking Elasticsearch:**
```javascript
import { mockEsClient } from 'test_utils/mock_es_client';

const client = mockEsClient();
client.search.returns(Promise.resolve({ hits: { hits: [] } }));
```

**Mocking Angular Services:**
```javascript
let mockService;

beforeEach(ngMock.module('app/myapp', ($provide) => {
  $provide.service('myService', () => {
    mockService = {
      getData: sinon.stub().returns(Promise.resolve([]))
    };
    return mockService;
  });
}));
```

**Page Objects (Functional Tests):**
```javascript
// test/functional/page_objects/my_page.js
export function MyPageProvider({ getService }) {
  const testSubjects = getService('testSubjects');
  const find = getService('find');

  class MyPage {
    async clickButton() {
      await testSubjects.click('myButton');
    }

    async getTitle() {
      return await testSubjects.getVisibleText('pageTitle');
    }
  }

  return new MyPage();
}
```

---

## Common Tasks

### Task 1: Add a New API Endpoint

**Steps:**

1. **Add route in plugin's server code:**

```javascript
// src/core_plugins/my_plugin/server/routes/api/my_endpoint.js
export function registerMyEndpoint(server) {
  server.route({
    method: 'GET',
    path: '/api/my_plugin/data',
    handler: async (req, reply) => {
      const { callWithRequest } = server.plugins.elasticsearch.getCluster('data');

      try {
        const resp = await callWithRequest(req, 'search', {
          index: 'my-index',
          body: {
            query: { match_all: {} }
          }
        });

        reply(resp.hits.hits);
      } catch (err) {
        reply(Boom.wrap(err));
      }
    }
  });
}
```

2. **Register route in plugin init:**

```javascript
// src/core_plugins/my_plugin/index.js
import { registerMyEndpoint } from './server/routes/api/my_endpoint';

export default function (kibana) {
  return new kibana.Plugin({
    init(server) {
      registerMyEndpoint(server);
    }
  });
}
```

3. **Add tests:**

```javascript
// test/api_integration/apis/my_plugin/my_endpoint.js
export default function ({ getService }) {
  const supertest = getService('supertest');

  describe('my endpoint', () => {
    it('should return data', async () => {
      await supertest
        .get('/api/my_plugin/data')
        .expect(200);
    });
  });
}
```

4. **Test:**

```bash
npm run elasticsearch
npm run dev
# In another terminal:
curl http://localhost:5601/api/my_plugin/data
```

### Task 2: Add a New Visualization Type

**Steps:**

1. **Create visualization plugin:**

```bash
mkdir -p src/core_plugins/my_vis/public
cd src/core_plugins/my_vis
```

2. **Create index.js:**

```javascript
// src/core_plugins/my_vis/index.js
export default function (kibana) {
  return new kibana.Plugin({
    uiExports: {
      visTypes: ['plugins/my_vis/my_vis']
    }
  });
}
```

3. **Create visualization definition:**

```javascript
// src/core_plugins/my_vis/public/my_vis.js
import { VisFactoryProvider } from 'ui/vis/vis_factory';
import { VisSchemasProvider } from 'ui/vis/schemas';
import { MyVisComponent } from './my_vis_component';

function MyVisProvider(Private) {
  const VisFactory = Private(VisFactoryProvider);
  const Schemas = Private(VisSchemasProvider);

  return VisFactory.createReactVisualization({
    name: 'my_vis',
    title: 'My Visualization',
    icon: 'fa-star',
    description: 'My custom visualization type',

    visConfig: {
      component: MyVisComponent,
    },

    schemas: new Schemas([
      {
        group: 'metrics',
        name: 'metric',
        title: 'Metric',
        min: 1,
        max: 1,
        aggFilter: ['count', 'avg', 'sum'],
        defaults: [{ type: 'count', schema: 'metric' }]
      },
      {
        group: 'buckets',
        name: 'segment',
        title: 'Segment',
        min: 0,
        max: 1,
        aggFilter: ['terms', 'date_histogram']
      }
    ]),
  });
}

// Register visualization
import { uiModules } from 'ui/modules';
uiModules.get('kibana/my_vis', [])
  .factory('myVisType', MyVisProvider);
```

4. **Create React component:**

```javascript
// src/core_plugins/my_vis/public/my_vis_component.js
import React, { Component } from 'react';

export class MyVisComponent extends Component {
  render() {
    const { visData } = this.props;

    return (
      <div className="myVis">
        <h2>My Visualization</h2>
        <pre>{JSON.stringify(visData, null, 2)}</pre>
      </div>
    );
  }
}
```

5. **Test in browser:**

```bash
npm run dev
# Navigate to Visualize, click "Create visualization", find "My Visualization"
```

### Task 3: Modify Dashboard Behavior

**Example: Add a new dashboard feature**

1. **Locate dashboard code:**

```bash
cd src/core_plugins/kibana/public/dashboard
ls -la
# Key files:
# - dashboard_app.js (main app logic)
# - dashboard_state.js (state management)
# - panel/ (panel management)
```

2. **Read existing code:**

```bash
cat dashboard_app.js | head -50
cat dashboard_state.js | head -50
```

3. **Make changes following existing patterns:**

```javascript
// Example: Add a new method to dashboard_state.js

// Find the DashboardState class
class DashboardState {
  // ... existing methods

  // Add new method following existing style
  myNewFeature() {
    // Implementation
  }
}
```

4. **Update tests:**

```javascript
// src/core_plugins/kibana/public/dashboard/__tests__/dashboard_state.test.js

describe('DashboardState', () => {
  // ... existing tests

  it('myNewFeature should work correctly', () => {
    const state = new DashboardState();
    state.myNewFeature();
    expect(state.someProp).to.equal('expected');
  });
});
```

5. **Test:**

```bash
npm run test:browser -- --grep="DashboardState"
npm run dev
# Manually test in browser at http://localhost:5601/app/kibana#/dashboards
```

### Task 4: Fix a Bug

**Process:**

1. **Reproduce the bug:**
   - Start dev server: `npm run dev`
   - Navigate to affected area
   - Document steps to reproduce

2. **Locate relevant code:**
   - Use grep/search to find relevant files
   - Check error messages for file paths
   - Look at stack traces

3. **Write a failing test:**
```javascript
it('should not have the bug', () => {
  // Test that currently fails
  const result = buggyFunction();
  expect(result).to.equal('correct value');
});
```

4. **Fix the bug:**
   - Make minimal changes
   - Follow existing code style
   - Add comments if logic is complex

5. **Verify fix:**
```bash
npm run test:quick           # Unit tests pass
npm run dev                  # Manual testing
node scripts/eslint [file]   # Style check
```

6. **Update tests:**
   - Ensure the new test passes
   - Add additional edge case tests if needed

---

## Gotchas & Pitfalls

### Build & Development Issues

#### 1. Webpack Unsafe Cache

**Problem:** Changes not reflected after modification

**Symptoms:**
- Deleted file still referenced in bundle
- Module resolution errors after file move

**Solution:**
```yaml
# Add to config/kibana.dev.yml
optimize.unsafeCache: false
```

Or restart dev server:
```bash
# Ctrl+C to stop
npm run dev
```

#### 2. Node Version Mismatch

**Problem:** Build fails or runtime errors

**Symptoms:**
- `npm install` errors
- Native module compile failures
- Unexpected behavior

**Solution:**
```bash
# Check version
node --version
# Should be 6.17.0

# Use nvm to switch
nvm use 6.17.0
```

#### 3. Port Already in Use

**Problem:** Cannot start dev server

**Symptoms:**
```
Error: listen EADDRINUSE :::5601
```

**Solution:**
```bash
# Find process using port 5601
lsof -ti:5601
# Kill it
kill -9 $(lsof -ti:5601)

# Or use different port
# In config/kibana.dev.yml:
server.port: 5602
```

### Testing Issues

#### 4. Flaky Tests

**Known Flaky Tests:**
- `test/functional/apps/management/_index_pattern_results_sort.js`
- Some map visualization tests

**If a test is flaky:**
1. Run it multiple times to confirm
2. Check if it's already disabled in code
3. Add `.skip()` temporarily if blocking development
4. File issue to fix properly

#### 5. Test Isolation

**Problem:** Tests pass individually but fail together

**Cause:** Shared state between tests

**Solution:**
```javascript
describe('my feature', () => {
  let myService;

  beforeEach(() => {
    // Reset state before each test
    myService = createFreshService();
  });

  afterEach(() => {
    // Clean up after each test
    myService.destroy();
  });
});
```

#### 6. Async Test Timeouts

**Problem:** Tests timeout with "Error: Timeout of 2000ms exceeded"

**Solution:**
```javascript
// Increase timeout for slow tests
it('slow operation', async function () {
  this.timeout(10000);  // 10 seconds
  await slowOperation();
});
```

### Code Issues

#### 7. Private Dependency Injection

**Problem:** `Private is not defined`

**Cause:** Forgot to inject `Private` service

**Solution:**
```javascript
// Wrong:
app.controller('MyCtrl', function ($scope) {
  const MyService = Private(MyServiceProvider);  // Error!
});

// Correct:
app.controller('MyCtrl', function ($scope, Private) {
  const MyService = Private(MyServiceProvider);  // Works!
});
```

#### 8. Module Circular Dependencies

**Problem:** `Cannot read property 'X' of undefined`

**Cause:** Circular imports between modules

**Solution:**
- Refactor to break circular dependency
- Extract shared code to separate module
- Use dynamic imports if necessary

#### 9. Angular Digest Cycle Issues

**Problem:** UI not updating after data change

**Cause:** Changes made outside Angular digest cycle

**Solution:**
```javascript
// Wrong:
setTimeout(() => {
  $scope.data = newData;  // Won't update UI
}, 1000);

// Correct:
$timeout(() => {
  $scope.data = newData;  // Will update UI
}, 1000);

// Or manually trigger:
setTimeout(() => {
  $scope.$apply(() => {
    $scope.data = newData;
  });
}, 1000);
```

### Elasticsearch Issues

#### 10. ES Version Compatibility

**Problem:** Kibana won't connect to Elasticsearch

**Cause:** Version mismatch

**Requirements:**
- Kibana 5.6.x requires Elasticsearch 5.6.x
- Minor version can be different (e.g., Kibana 5.6.16 + ES 5.6.10)
- Major version must match

**Check:**
```bash
# Elasticsearch version
curl http://localhost:9200
# Should show version 5.6.x

# Kibana version
cat package.json | grep version
# Should show 5.6.16
```

#### 11. Index Pattern Not Found

**Problem:** `No default index pattern. You must select or create one.`

**Solution:**
```bash
# Create index pattern via API
curl -XPOST http://localhost:5601/api/saved_objects/index-pattern/logstash-* \
  -H 'Content-Type: application/json' \
  -H 'kbn-xsrf: true' \
  -d '{
    "attributes": {
      "title": "logstash-*",
      "timeFieldName": "@timestamp"
    }
  }'

# Or use UI: Management → Index Patterns → Create Index Pattern
```

### Style & Linting Issues

#### 12. ESLint Errors on Commit

**Problem:** Commit blocked by pre-commit hook

**Cause:** Linting errors in changed files

**Solution:**
```bash
# Check what's wrong
node scripts/eslint

# Auto-fix if possible
node scripts/eslint --fix

# If fix doesn't work, manually address issues
```

#### 13. LESS/SCSS Build Errors

**Problem:** `Cannot find @import 'variables'`

**Cause:** Incorrect import path

**Solution:**
```less
// Wrong:
@import 'variables';

// Correct (use full path from ui/styles):
@import (reference) "~ui/styles/variables";
```

---

## File Location Guide

### Finding Files by Feature

| Feature | Primary Location |
|---------|------------------|
| **Discover** | `src/core_plugins/kibana/public/discover/` |
| **Visualize** | `src/core_plugins/kibana/public/visualize/` |
| **Dashboard** | `src/core_plugins/kibana/public/dashboard/` |
| **Management** | `src/core_plugins/kibana/public/management/` |
| **Dev Tools Console** | `src/core_plugins/console/` |
| **Timelion** | `src/core_plugins/timelion/` |
| **Metrics (TSVB)** | `src/core_plugins/metrics/` |
| **Server Config** | `src/server/config/` |
| **HTTP Server** | `src/server/http/` |
| **Plugin System** | `src/server/plugins/` |
| **SavedObjects** | `src/server/saved_objects/` |
| **UI Framework** | `src/ui/public/` |
| **Visualization Library** | `src/ui/public/vislib/` |
| **Data Fetching** | `src/ui/public/courier/` |
| **State Management** | `src/ui/public/state_management/` |
| **KUI Components** | `ui_framework/components/` |

### Finding Files by Type

| Type | Locations |
|------|-----------|
| **Server Routes** | `src/core_plugins/*/server/routes/` |
| **API Handlers** | `src/core_plugins/*/server/routes/api/` |
| **Angular Controllers** | `src/*/public/*_controller.js` |
| **Angular Directives** | `src/*/public/*_directive.js` |
| **React Components** | `src/*/public/*Component.js` or `ui_framework/components/` |
| **Visualizations** | `src/core_plugins/*_vis/` |
| **Tests (Unit)** | `**/__tests__/*.js` or `*.test.js` |
| **Tests (Functional)** | `test/functional/apps/` |
| **Tests (API)** | `test/api_integration/apis/` |
| **Page Objects** | `test/functional/page_objects/` |
| **Services** | `test/functional/services/` |
| **Config** | `config/*.yml` |
| **Build Tasks** | `tasks/config/*.js` |
| **Documentation** | `docs/` |
| **Style Guides** | `style_guides/` |

### Common File Patterns

**Plugin Structure:**
```
src/core_plugins/my_plugin/
├── index.js                           # Plugin definition
├── package.json                       # Plugin metadata
├── public/                            # Client-side code
│   ├── app.js                         # Main app entry
│   ├── my_controller.js               # Angular controller
│   ├── my_directive.js                # Angular directive
│   ├── components/                    # React components
│   │   └── MyComponent.js
│   ├── lib/                           # Utilities
│   │   └── helpers.js
│   ├── styles/                        # Styles
│   │   └── main.less
│   └── __tests__/                     # Tests
│       └── my_controller.test.js
└── server/                            # Server-side code
    ├── routes/                        # Route handlers
    │   └── api/
    │       └── my_endpoint.js
    └── lib/                           # Server utilities
        └── helpers.js
```

---

## Advanced Topics

### Debugging Techniques

#### Server-Side Debugging

```bash
# Run with Node inspector
node --inspect bin/kibana

# Or with dev server
node --inspect node_modules/.bin/grunt dev

# Then open chrome://inspect in Chrome
```

#### Client-Side Debugging

1. **Chrome DevTools:**
   - Open DevTools (F12)
   - Sources tab → Webpack sources
   - Set breakpoints in original source

2. **Debug Angular:**
```javascript
// In browser console
angular.element(document.body).scope()      // Get root scope
angular.element($0).scope()                  // Get selected element scope
angular.element($0).isolateScope()           // Get directive isolated scope
```

3. **Debug Redux:**
```javascript
// Access store from console (if exposed)
window.__REDUX_DEVTOOLS_EXTENSION__
```

#### Functional Test Debugging

```bash
# Run tests with browser visible
node scripts/functional_test_runner --debug

# Run single test
node scripts/functional_test_runner --grep="my test" --debug

# Tests will pause before closing browser
```

### Performance Optimization

#### Bundle Size

```bash
# Analyze bundle
npm run build
# Check target/ for bundle sizes

# Identify large dependencies
du -sh target/kibana/optimize/bundles/*
```

#### Profiling

1. **Client-Side:**
   - Chrome DevTools → Performance tab
   - Record profile while using feature
   - Look for long tasks, layout thrashing

2. **Server-Side:**
```javascript
// Add timing logs
const start = Date.now();
await expensiveOperation();
server.log(['timing'], `Operation took ${Date.now() - start}ms`);
```

### Customization Points

#### Custom Kibana Config

```yaml
# config/kibana.dev.yml (gitignored)
server.port: 5602
server.host: "0.0.0.0"

elasticsearch.url: "http://es-host:9200"
elasticsearch.username: "elastic"
elasticsearch.password: "changeme"

logging.dest: stdout
logging.verbose: true

# Custom plugin paths
plugins.paths: ["/path/to/my/plugin"]
```

#### Custom Plugin Development

See `src/core_plugins/` for examples. Key steps:

1. Create plugin directory
2. Add `index.js` with plugin definition
3. Define `uiExports` for client-side code
4. Add routes in `init()` for server-side
5. Place in `plugins/` or add to `plugins.paths` config

---

## Getting Help

### Documentation Resources

1. **In This Repo:**
   - `CONTRIBUTING.md` - Setup and contribution guidelines
   - `style_guides/` - Architecture and code style
   - `docs/` - Feature documentation
   - `ui_framework/README.md` - UI component docs

2. **External:**
   - [Elastic Kibana Docs](https://www.elastic.co/guide/en/kibana/5.6/index.html)
   - [Kibana GitHub Wiki](https://github.com/elastic/kibana/wiki)
   - [Elastic Discuss Forums](https://discuss.elastic.co/c/kibana)

### Common Commands Reference

```bash
# Development
npm run dev                              # Start dev server
npm start                                # Start production server
npm run elasticsearch                    # Start ES (requires Java)
node scripts/makelogs                    # Generate sample data

# Testing
npm test                                 # All tests
npm run test:quick                       # Fast unit tests
npm run test:server                      # Server tests
npm run test:browser                     # Browser tests
npm run test:ui                          # Functional tests
node scripts/functional_test_runner      # Functional test runner

# Code Quality
node scripts/eslint                      # Lint all
node scripts/eslint --fix                # Auto-fix linting
npm run precommit                        # Pre-commit checks

# Building
npm run build                            # Build all
npm run release                          # Create release packages

# UI Framework
npm run uiFramework:start                # Start UI docs (port 8020)
npm run uiFramework:build                # Build UI docs

# Utilities
npm run checkLicenses                    # Check dependency licenses
node scripts/mocha [file]                # Run specific mocha test
```

---

## Conclusion

This guide should help you navigate and contribute to the Kibana 5.6.16 codebase effectively. Key takeaways:

1. **Always read existing code** in the area you're modifying
2. **Follow established patterns** rather than introducing new ones
3. **Write tests** for any functionality changes
4. **Check style guides** in `style_guides/` for conventions
5. **Run linter and tests** before committing

Remember: This is a mature, stable branch. Focus on bug fixes and maintenance rather than major refactors.

**When in doubt:**
- Check `CONTRIBUTING.md`
- Look at recent commits for examples
- Search for similar code in the codebase
- Consult style guides in `style_guides/`

Happy coding!

---

**Document Version:** 1.0
**Maintained By:** AI Assistant (Claude)
**Last Updated:** 2025-11-16
**Feedback:** Update this document as the codebase evolves
