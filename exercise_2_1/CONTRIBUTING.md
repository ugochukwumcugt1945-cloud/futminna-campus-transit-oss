# contrubuting Guidelines

## Branch Naming Convention 

All contributors must create aa sperate branch before making changes.

-`feature/`: Used when adding a new feature.
-`fix/`: Used when correcting a bug.
-`docs/`: Used when updating documentation.

Examples:
-feature/bus-tracking 
-fix/login-error
-docs/update-readme 

contributors should use clear, lowercase branch names with hyphens.

## Commit Message Covention 

We follow the conventional commits format:

type:short description 

Examples:
-feat:add bus location tracking 
-fix:correct shuttle route error 
-docs:update project documentation 
-test:add bus tracking tests 

commit messages should be clear,brief,and written in the imperative mood.

## Pull Request Requirements

Every Pull Request must:

1.Have a clear title describing the change. 
2.Explain what was changed and why. 
3.Be linked to a related issue where applicable. 
4.Pass all required tests and checks.
5.Include update doucumentation when necessary. 
6.be reviewed and approved by at least one maintainer befor merging.

contributors should keep Pull Requests focused on one task and review comments before merging.

## 4. Comparison of Open-Core and Managed SaaS

| Criteria | Open-Core | Managed SaaS |
|---|---|---|
| Software access | Basic version is free | Access is provided through a hosted service |
| Revenue | Premium features and support | Monthly or annual subscriptions |
| Hosting | Universities may host their own systems | Provider manages hosting |
| Maintenance | Shared between users and maintainers | Mainly handled by the provider |
| Flexibility | Universities can customize the source code | Customization depends on the service agreement |
| Main challenge | Maintaining free and paid feature balance | Hosting costs and internet reliability |

### Recommended Approach

A combination of both models can support the long-term sustainability of FUTMINNA Campus Transit OSS.

The project can remain open-source while universities that need convenience and managed infrastructure pay for hosted services, additional features, and technical support.

## 5. Deployment Strategy for Nigerian Universities

The FUTMINNA Campus Transit OSS project can be introduced to other Nigerian universities through a gradual deployment strategy.

### Implementation Steps

1.Begin with a pilot deployment at FUTMINNA.
2.Work with the university transport department to identify shuttle routes and vehicles.
3.Train drivers, transport administrators, and relevant staff.
4.Collect feedback from students and university staff.
5.Improve the system based on user feedback.
6.Expand the platform to other universities.

### Important Considerations

-Internet connectivity may vary across campuses.
-The system should support affordable devices and low-bandwidth connections.
-Universities should have control over their transportation data.
-Deployment costs should be affordable for institutions.
-Technical training and local support should be available.

### Expansion Opportunities

After successful implementation at FUTMINNA, the project can be adapted for other Nigerian universities using configurable routes, transport policies, and administrative settings.