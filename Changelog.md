# Work in Progress (0.2.0)

## General

* SolutionInspector.exe is now available on NuGet.org as well (<https://www.nuget.org/packages/SolutionInspector.Console/>).
* SolutionInspector's code now has 100% coverage by tests.

## ObjectModel
* SolutionInspector now has better support for project items that contain wildcards (*) in their include/exclude paths or links (IProjectItem has 3 new properties: IsLink, IsIncludedByWildcard, WildcardInclude, WildcardExclude).

## Rules
* **AllProjectReferencesMustBeValidRule**: Verifies that all ProjectReferences in the project are valid (i.e. point to existing csproj files included in the solution and have the correct project GUID).
* **AllProjectGuidsMustBeUniqueRule**: Verifies that every project in the solution has a unique GUID.
* **AllNuGetReferenceHintPathsMustBeValidRule**: Verifies that all NuGet references in the project have correct hint paths (pointing to an actually existing file). 

# 0.1.0

* Initial release