# experimental_basket-mobile

## Content

this repo will be created and managed by system repository https://github.com/padreSVK/experimental_.basket-system

all backstage entities will be in namespace `experiments`, for all references use full qualified name <kind>:<namespace>/<name>
all entities have owner group:experiments/team-bravo and belongs under system `basket`

## Components

* **Kind: Component, type: ios-component**
  * basket-ios-component - iOS mobile component for basket functionality
  * consumesApis:
    * api:experiments/basket-v2-api
    * api:experiments/basket-v3-api

* **Kind: Component, type: android-component**
  * basket-android-component - Android mobile component for basket functionality
  * consumesApis:
    * api:experiments/basket-v1-api
    * api:experiments/basket-v2-api
    * api:experiments/basket-v3-api

## Structure

```
experimental_basket-mobile/
├── catalog-info.yaml (Location entity with wildcard reference)
└── components/
    ├── basket-ios-component.yaml (iOS component)
    └── basket-android-component.yaml (Android component)
```

## Purpose

This repository contains the mobile application components for the basket system, providing:
- iOS native component for basket operations
- Android native component for basket operations
- Integration with backend APIs (v1, v2, v3)
- Mobile-optimized user experience for shopping cart management

## API Integration

- **iOS Component**: Uses basket-v2-api and basket-v3-api for newer API features
- **Android Component**: Uses all three API versions (v1, v2, v3) for broader compatibility
