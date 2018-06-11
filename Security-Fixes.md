5.1.7
```
- Prevent XSS injection possibility from editing name from frontend and not escaping it when displaying it in the dropdown menu in the backend on the users list. 
https://github.com/rappasoft/laravel-5-boilerplate/commit/955235f6c4e73421ae487972bd15e8a7489172cf#diff-8ff683b4970e815ccb67de80f005d34aR151
```

4.3.0
```
- Limit user/role CRUD to just administrators to disallow other people from promoting their own accounts.
```

4.0.9
```
- Session expire on browser close to true to fix remember me
```

4.0.8
```
- Use normal blade syntax to prevent use of XSS in history output
- Remove other html entities from history text since they're being escaped now.
```

4.0.7
```
- Add default rendering of text to datatable columns that can be edited by users on front or back ends to prevent XSS attacks since datatables spits out html directly and we can't control it with blade.
```

3.1.6
```
- Prevent login chaining using the "Login As" feature.
```

2.3.1
```
- Fixed security problem described here https://github.com/rappasoft/laravel-5-boilerplate/issues/336.
```

2.2.18
```
- Security Patch: Fixed hasMultiple permission checker calling old boilerplate method.

Fix: https://github.com/rappasoft/laravel-5-boilerplate/commit/b45cf3757a32a51d06daf2e4fc5a6aa7f39d9395
```

2.2.14
```
- Security Patch: User passwords weren't being hashed when changed from backend. 

Fix: https://github.com/rappasoft/laravel-5-boilerplate/commit/3db2d2119fe8ceab6e074f85fee3a795c76a1011
```

1.7.8
```
- Fixed so social users can't login if their account has been banned or deactivated.
- See commit: https://github.com/rappasoft/laravel-5-boilerplate/commit/be659b1fe9f2f32be0d1f02be7de2feb9aee4a88
```