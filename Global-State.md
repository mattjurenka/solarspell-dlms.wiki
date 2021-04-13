In this application, the "Model" part of Model View Controller is almost entirely located in frontend/src/js/context/global_state.tsx. This is where all of the bindings to the Django API live, and where all content, metadata, library (etc.) data is stored. global_state organizes its methods into APIs, organized as the following (taken from frontend/src/js/types.d.ts)
```
interface APIs {
     contents_api: ContentsAPI
     lib_versions_api: LibraryVersionsAPI
     lib_assets_api: LibraryAssetsAPI                                                       
     users_api: UsersAPI // Used to support specific users creating a library version
     lib_modules_api: LibraryModulesAPI                                                     
     metadata_api: MetadataAPI
     utils_api: UtilsAPI // At time of writing only used to get information about the state of this disk             
}
```
These APIs are exposed to components via props. If you want to allow an API to be accessed by some component, you need to propagate it down the tree.

Make sure that you actually look at what each API method does in the code before calling it, as some have side effects that may not be desirable.