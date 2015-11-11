## Changelog

###1.7.2
```
- Merged up to laravel commit: 8476df5c9eeb1489db64f7aa3456b38ae74d090d
- New validation line in lang file needs translation (required_unless)
```

###1.7.1
```
- Ability to have default role config be either an id or a name.
```

###1.7.0
```
- Replaced laravel/html with laravelcollective/html as per request.
```

###1.6.9
```
- Updated pt-BR strings by @dgallinari 
- Updated dependencies by @jarod51
- Language switcher fix for route caching by @timgws
```

###1.6.8
```
- Fixed typo that causes composer to crash on Linux systems
```

###1.6.7
```
- Merge up to laravel commit: 421c0d0abae9d9fb3cfc7fdcb25fe7e2d86df630
```

###1.6.6
```
- Added French translation by @jarod51
```

###1.6.5
```
- Added Spanish to missing language menu
```

###1.6.4
```
- Spanish translation by @ltiisidii
```

###1.6.3
```
- Sqlite hotfix for seeds
- Updated italian language files
```

###1.6.2
```
- Fixed error in Backend\EloquentPermissionRepository.php to check if dependencies are set before counting them.
```

###1.6.1
```
- Fixed broken image link in backend dropdown to user gravatar for example.
```

###1.6
```
- Converted all access() helpers in views to blade extensions.
- Cleaned up all access models. Extracted all relationships and attributes to separate trait classes.
- Move traits from services folder and integrate them into user traits.
- Made sure permissions remove its foreign key dependencies when being deleted.
```

###1.5.6
```
- Blade extension overhaul.
  Removed old blade functions and replaced with native blade directives.
  NEW: role, roles, needsroles
  NEW: permission, permissions, needspermissions
  
  See documentation for details.
```

###1.5.5
```
- Fixed user being able to login with unconfirmed account by resetting
  password, by overriding default password reset function to check
  if user is confirmed.
```

###1.5.4
```
- The people spoke. Removed visual installer.
```

###1.5.3
```
- Removed key generator from installer as it should be done beforehand or creates error.
```

###1.5.2
```
- Russian translation pack by @Sogl
```

###1.5.1
```
- Implemented Gravatar plugin
```

###1.5
```
- Added a visual installer that will run all of the installation commands through
  a series of screens. Good for users installing application on servers without
  composer/SSH access.

  Checks dependencies, folder permissions, creates keys, migrates, seeds, etc.
```

###1.4.4
```
- Added a section to permissions called Permission Dependencies,
  where you can specify that the use of one permission can be dependent
  on the use or one or more permissions. See Permission Dependencies
  section of read me.
```

###1.4.3
```
- Fixed Swedish backend welcome message.
- Altered active menu on sidebar to keep menu open when navigating through links in dropdown.
- by Daniel Blomdahl (@blomdahldaniel)
```

###1.4.2
```
- Added Swedish language pack authored by Daniel Blomdahl (@blomdahldaniel)
```

###1.4.1
```
- Updated Italian language pack for 1.4 release.
```

###1.4
```
- Created new Access Control Library
- Started Changelog
```