## Table of Contents
1. [Overview](#overview)
2. [Project Organization](#project-organization)
3. [Core Modules](#core-modules)
4. [Feature Modules](#feature-modules)
5. [How to Create Modules](#how-to-create-modules)
6. [Module Outcomes](#module-outcomes)
7. [Configuration Details](#configuration-details)

## Overview

This project uses **Tuist** as a project generation tool to maintain a modular iOS architecture. Tuist helps create and manage Xcode projects with consistent structure, following Clean Architecture principles and the TMA (Testing, Modularity, Architecture) pattern.

### Key Benefits
- **Consistent Structure**: All modules follow the same architecture patterns
- **Automated Generation**: Reduces boilerplate code and manual configuration
- **Modular Architecture**: Clear separation between core and feature modules
- **Testing Support**: Built-in test targets and test doubles
- **Dependency Management**: Clean dependency injection and module boundaries

## Project Organization

```
Tuist/
├── Package.swift                          # Tuist package configuration
├── ProjectDescriptionHelpers/             # Custom Tuist extensions
│   ├── CoreModuleConfiguration.swift      # Core module configuration
│   ├── FeatureModuleConfiguration.swift   # Feature module configuration
│   ├── TMAModuleConfiguration.swift       # TMA module factory
│   ├── Target+Extension.swift             # Target creation helpers
│   ├── Scheme+Extension.swift             # Scheme creation helpers
│   └── SettingsDictionary+Extension.swift # Build settings
└── Templates/                             # Module templates
    ├── core-module/                       # Core module template
    └── feature-module/                    # Feature module template
```

## Core Modules

Core modules provide foundational functionality that can be used across the entire application.

### Structure
```
Modules/Core/{ModuleName}/
├── Project.swift              # Tuist project configuration
├── {ModuleName}/              # Implementation target
│   └── Module.swift
├── {ModuleName}Interface/     # Interface target (public API)
│   └── ModuleInterface.swift
├── {ModuleName}Testing/       # Testing target (test doubles)
│   └── ModuleTesting.swift
└── {ModuleName}Tests/         # Unit tests target
    └── ModuleTests.swift
```

### Architecture Pattern: TMA (Testing, Modularity, Architecture)
- **Interface**: Defines the public API contract
- **Implementation**: Contains the actual implementation
- **Testing**: Provides test doubles (mocks, stubs, spies)
- **Tests**: Contains unit tests for the implementation

### Example: Networking Module
```swift
// Modules/Core/Networking/Project.swift
import ProjectDescription
import ProjectDescriptionHelpers

let configuration = CoreModuleConfiguration(
    name: "Networking"
)

let project = Project.tmaModule(
    configuration: configuration,
    additionalDependencies: [
        // Module-specific dependencies
    ],
    unitTestsDependencies: [
        .target(name: "NetworkingInterface")
    ]
)
```

## Feature Modules

Feature modules implement specific business features following Clean Architecture principles.

### Structure
```
Modules/Features/{FeatureName}/
├── Project.swift              # Tuist project configuration
├── {FeatureName}/             # Presentation layer (ViewModels, Views)
│   └── {FeatureName}ViewModel.swift
├── {FeatureName}Domain/       # Domain layer (business logic)
│   └── {FeatureName}Domain.swift
├── {FeatureName}Data/         # Data layer (repositories, data sources)
│   └── {FeatureName}Repository.swift
├── {FeatureName}Testing/      # Testing target (test doubles)
│   └── {FeatureName}Testing.swift
├── {FeatureName}Tests/        # Presentation tests
│   └── {FeatureName}Tests.swift
├── {FeatureName}DomainTests/  # Domain tests
│   └── {FeatureName}DomainTests.swift
└── {FeatureName}DataTests/    # Data tests
    └── {FeatureName}DataTests.swift
```

### Clean Architecture Layers
- **Presentation**: UI logic, ViewModels, user interaction
- **Domain**: Business logic, use cases, entities
- **Data**: Data access, repositories, external services
- **Testing**: Test doubles for all layers

## How to Create Modules

### Prerequisites
1. Install Tuist: [Tuist Documentation](https://docs.tuist.dev/en/guides/quick-start/install-tuist)
2. Ensure you're in the project root directory

### Creating a Core Module

1. **Generate the module structure**:
   ```bash
   tuist scaffold core-module --name YourModuleName
   ```

2. **Navigate to the generated module**:
   ```bash
   cd Modules/Core/YourModuleName
   ```

3. **Customize the Project.swift file**:
   ```swift
   import ProjectDescription
   import ProjectDescriptionHelpers

   let configuration = CoreModuleConfiguration(
       name: "YourModuleName"
   )

   let project = Project.tmaModule(
       configuration: configuration,
       additionalDependencies: [
           // Add your dependencies here
       ],
       unitTestsDependencies: [
           .target(name: "YourModuleNameInterface")
       ]
   )
   ```

4. **Generate the Xcode project**:
   ```bash
   tuist generate
   ```

### Creating a Feature Module

1. **Generate the module structure**:
   ```bash
   tuist scaffold feature-module --name YourFeatureName
   ```

2. **Navigate to the generated module**:
   ```bash
   cd Modules/Features/YourFeatureName
   ```

3. **Customize the Project.swift file**:
   ```swift
   import ProjectDescription
   import ProjectDescriptionHelpers

   let configuration = FeatureModuleConfiguration(
       name: "YourFeatureName"
   )

   let project = Project.featureModule(
       configuration: configuration,
       presentationDependencies: [
           // UI framework dependencies
       ],
       domainDependencies: [
           // Domain layer dependencies
       ],
       dataDependencies: [
           // Data layer dependencies (e.g., networking)
       ],
       testDependencies: [
           // Test framework dependencies
       ]
   )
   ```

4. **Generate the Xcode project**:
   ```bash
   tuist generate
   ```

## Module Outcomes

### Core Module Outcomes

When you create a core module, Tuist generates:

#### 1. **Four Targets**:
- **`{ModuleName}`**: Implementation framework
- **`{ModuleName}Interface`**: Interface framework (public API)
- **`{ModuleName}Testing`**: Testing framework (test doubles)
- **`{ModuleName}Tests`**: Unit tests bundle

#### 2. **Bundle IDs**:
- `br.com.tvshowsapp.{ModuleName}`
- `br.com.tvshowsapp.{ModuleName}Interface`
- `br.com.tvshowsapp.{ModuleName}Testing`
- `br.com.tvshowsapp.{ModuleName}Tests`

#### 3. **Dependencies**:
- Implementation depends on Interface
- Testing depends on Interface
- Tests depend on Implementation and Testing

#### 4. **Scheme**:
- Single scheme that builds the implementation and runs tests

### Feature Module Outcomes

When you create a feature module, Tuist generates:

#### 1. **Seven Targets**:
- **`{FeatureName}`**: Presentation framework
- **`{FeatureName}Domain`**: Domain framework
- **`{FeatureName}Data`**: Data framework
- **`{FeatureName}Testing`**: Testing framework
- **`{FeatureName}Tests`**: Presentation tests
- **`{FeatureName}DomainTests`**: Domain tests
- **`{FeatureName}DataTests`**: Data tests

#### 2. **Bundle IDs**:
- `br.com.tvshowsapp.{FeatureName}`
- `br.com.tvshowsapp.{FeatureName}Domain`
- `br.com.tvshowsapp.{FeatureName}Data`
- `br.com.tvshowsapp.{FeatureName}Testing`
- `br.com.tvshowsapp.{FeatureName}Tests`
- `br.com.tvshowsapp.{FeatureName}DomainTests`
- `br.com.tvshowsapp.{FeatureName}DataTests`

#### 3. **Dependencies**:
- Presentation depends on Domain
- Data depends on Domain
- All test targets depend on Testing
- Each layer has its own test target

#### 4. **Scheme**:
- Single scheme that builds the presentation target and runs all tests

## Configuration Details

### Core Module Configuration

```swift
public struct CoreModuleConfiguration: Sendable {
    let name: String
    let bundleId: String
    let organizationName: String
    
    // Computed properties for target names
    var interfaceName: String { "\(name)Interface" }
    var testingName: String { "\(name)Testing" }
    var testsName: String { "\(name)Tests" }
    
    // Computed properties for bundle IDs
    var moduleBundleId: String { "\(bundleId).\(name)" }
    var interfaceBundleId: String { "\(bundleId).\(interfaceName)" }
    var testingBundleId: String { "\(bundleId).\(testingName)" }
    var testsBundleId: String { "\(bundleId).\(testsName)" }
}
```

### Feature Module Configuration

```swift
public struct FeatureModuleConfiguration: Sendable {
    let name: String
    let bundleId: String
    let organizationName: String
    
    // Feature-specific target names
    var domainName: String { "\(name)Domain" }
    var dataName: String { "\(name)Data" }
    var testingName: String { "\(name)Testing" }
    
    // Test target names
    var presentationTestsName: String { "\(name)Tests" }
    var domainTestsName: String { "\(name)DomainTests" }
    var dataTestsName: String { "\(name)DataTests" }
    
    // Bundle IDs for all targets
    // ... (similar pattern to core modules)
}
```

### Build Settings

All modules use common build settings:
```swift
static let commonBuildSettings: SettingsDictionary = [
    "SWIFT_VERSION": "5.0",
    "IPHONEOS_DEPLOYMENT_TARGET": "15.0",
    "MACOSX_DEPLOYMENT_TARGET": "14.2"
]
```
## Common Commands

```bash
# Generate all projects
tuist generate

# Generate specific project
tuist generate --path Modules/Core/YourModule

# Clean generated files
tuist clean

# Fetch dependencies
tuist fetch

# Edit project
tuist edit

# Show project graph
tuist graph
```

## Troubleshooting

### Common Issues

1. **Build Errors**: Ensure all dependencies are properly configured
2. **Missing Targets**: Check that all targets are included in the project configuration
3. **Scheme Issues**: Verify scheme configuration in the Project.swift file
4. **Dependency Conflicts**: Use interface targets to avoid circular dependencies

### Getting Help

- Check Tuist documentation: https://docs.tuist.dev/
- Review existing modules for examples
- Use `tuist --help` for command options
- Check the project's README for specific guidelines