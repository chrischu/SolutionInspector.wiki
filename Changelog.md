# Work in Progress (0.2.0)

## General

* SolutionInspector.exe is now available on NuGet.org as well ([https://www.nuget.org/packages/SolutionInspector.Console/](https://www.nuget.org/packages/SolutionInspector.Console/)).
* SolutionInspector's code now has 100% coverage by tests.

## ObjectModel
* SolutionInspector now has better support for project items that contain wildcards (*) in their include paths or links (IProjectItem has 3 new properties: IsLink, IsIncludedByWildcard, WildcardInclude).

# 0.1.0

* Initial release