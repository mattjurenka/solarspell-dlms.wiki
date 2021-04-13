For consistency, JSON API responses are standardized in the following way: (typescript notation)

```
interface APIResponse {
    success: boolean // success flag
    data: any // data returned by response
    error: any // object containing information about the error
}
```

A function that takes success, data, and error, and wraps it in a rest framework response that can be returned directly from a view can be found in content_management/standardize_format.py. A helper method `get_string_from_error` used by the frontend that takes an error object and looks for the first string can be found in frontend/src/js/utils.ts.

Not all API calls will return a response in this format but it is a standard we should continue with to the best of our ability.