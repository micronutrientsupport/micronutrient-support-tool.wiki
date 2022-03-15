# Feature Flags

The Micronutrient Support Tool utilises feature flags to help enable/disable access to areas of functionality which are under development.  The tool used for this is [Unleash](https://www.getunleash.io/open-source)

# Feature Flag UI

Feature flags can be created and toggled using the Unleash UI at https://feature-flags-ui.micronutrient.support/ e.g.

<img width="377" alt="image" src="https://user-images.githubusercontent.com/39411049/158360531-c793e0b2-1e97-4c73-8de1-30bd169c9e12.png">

Contact @bgsandan to setup flags and/or to request access.

# Feature Flag Environments

There are currently 4 supported environments for feature flags.  These can have different toggle settings and activation strategies/rollout:

* Staging-branch - Used in netlify/Github Actions pull request previews (likely to be the most lenient config)
* Staging-develop - Used in netlify/Github Actions preview for the develop branch head
* QA - Used for the https://preview.micronutrient.support QA/UAT environment (tagged version on develop)
* Production - The live public tool at https://tool.micronutrient.support (main branch)

# Using Feature flags in Angular

There are a number of utilities for utilising feature flags within the angular codebase:

* [Feature Flag Service](../blob/develop/src/app/services/featureFlags.service.ts).  This is loaded early in the app bootstrapping so should be available when requested.  Once injected into a component, feature flag status can be tested using the `isEnabled(flag: string)` and `isDisabled(flag: string)`.  

> Note: requesting a flag not configured in the Unleash UI will appear the same as if it were disabled.

* [Feature Flag Directive](../blob/develop/src/app/directives/feature-flag.directive.ts).  A directive which can be used in HTML templates and acts the same as an *ngIf.

``` <a *appFeatureFlag="'Flag1'">I am only visible if Flag1 is enabled for the current environment</a>```

* [Feature Flag Disable Directive](../blob/develop/src/app/directives/feature-flag.directive.ts).  A directive which sets the HTML disabled attribute for the element if the flag is enabled.

```<input appFeatureFlagDisable featureFlag="'DisableCheckbox'" type="checkbox" />```

> Note: This only works for basic elements.  Things like Angular material button require you to set the `[disabled]` attribute on the top level element which then gets propagated down to the child elements.  In this case it is better to inject the featureFlag service and use that to conditionally toggle the `[disabled]` attribute:

```<a [disabled]="featureFlagsServive.isDisabled('Flag2')" mat-raised-button>I am disabled if Flag 2 is disabled in the current environment</a>```

* [Feature Flag Directive](../blob/develop/src/app/guards/featureFlagGuard.ts). A route guard to conditionally allow routing to a page given the state of a feature flag.  Support `canActivate` to stop a user navigating to a page and `canLoad` to avoid lazy loading disabled routes.  The feature flag is set in the `data` attribute of the route config:

```     
{
    path: '/flaggedRoute,
    component: MyComponent,
    canActivate: [FeatureFlagGuard],
    canLoad: [FeatureFlagGuard],
    data: {
      featureFlag: 'Flag3'
    }
}
```