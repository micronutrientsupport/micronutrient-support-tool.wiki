# Creating angular wrapper application for @blaze/customer-feedback

## Setup angular library for the wrapper module
- `npx -p @angular/cli@13.3 ng new ng-customer-feedback --no-create-application`
- `cd ng-customer-feedback`
- `npx -p @angular/cli@13.3 ng generate library ng-customer-feedback`

## Clone customer-feedback stencil.js app
- `cd ../`
- `git clone --branch v0.1.1 https://github.com/BlazeSoftware/customer-feedback.git`
- `cd customer-feedback`

## Add angular output target to stencil.js app
- `npm install @stencil/angular-output-target --save-dev`
- edit stencil.config.js
- add
    ```JavaScript
    import { angularOutputTarget } from '@stencil/angular-output-target';
    ```
    to the imports
    and
    ```JavaScript
        angularOutputTarget({
          componentCorePackage: '@blaze/customer-feedback',
          directivesProxyFile: '../ng-customer-feedback/projects/ng-customer-feedback/src/lib/stencil-generated/components.ts',
          directivesArrayFile: '../ng-customer-feedback/projects/ng-customer-feedback/src/lib/stencil-generated/index.ts',
        }),
    ```
    to the `outputTargets` array
- `npm run build` (this generates files in ../ng-customer-feedback/projects/ng-customer-feedback/lib/stencil-generated)

## Update the angular wrapper app
- `cd ../ng-customer-feedback`
- update `projects/ng-customer-feedback/src/lib/ng-customer-feedback-module.ts`
- add
    ```JavaScript
    import { DIRECTIVES } from './stencil-generated';
    ```
    to the imports and 
    ```JavaScript
    @NgModule({
      declarations: [...DIRECTIVES],
      exports: [...DIRECTIVES],
    })
    ```    
- edit `projects/ng-customer-feedback/src/public-api.ts`
- add
    ```JavaScript
    export { DIRECTIVES } from './lib/stencil-generated';
    export * from './lib/stencil-generated/components';
    ```
- `npm run build`

## Link projects

- `cd ../customer-feedback`
- `npm link`
- `cd ../ng-customer-feedback`
- `npm link @blaze/customer-feedback`

## Build angular wrapper

- `npm run build`

## Publish package

- `cd dist/ng-customer-feedback`
- `npm login`
- `npm version <major, minor, patch>`
- `npm publish`