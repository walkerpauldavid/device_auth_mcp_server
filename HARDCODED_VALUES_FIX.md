# Hardcoded Values Removal - OAuth MCP Server

## Summary
Removed all hardcoded OAuth scope defaults from server.py to ensure the server uses ONLY the values from the .env file.

## Problem
The server had hardcoded default values for OAuth scopes in multiple places:
- Microsoft Graph API scope: `https://graph.microsoft.com/.default`
- Omada API scope: `api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default`

This meant that even if you set `OAUTH2_SCOPE` in the .env file, the code would fall back to hardcoded values when the scope parameter wasn't provided.

## Changes Made

### 1. Fixed `AzureOAuth2Client.get_access_token()` (Lines 86-100)

**Before:**
```python
if scope is None:
    scope = os.getenv("OAUTH2_SCOPE", "api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default")
```

**After:**
```python
if scope is None:
    scope = os.getenv("OAUTH2_SCOPE")
    if not scope:
        raise ValueError("OAUTH2_SCOPE must be set in .env file or provided as parameter")
```

### 2. Fixed `get_cached_token()` (Lines 230-234)

**Before:**
```python
if scope is None:
    scope = os.getenv("OAUTH2_SCOPE", "https://graph.microsoft.com/.default")
```

**After:**
```python
if scope is None:
    scope = os.getenv("OAUTH2_SCOPE")
    if not scope:
        raise ValueError("OAUTH2_SCOPE must be set in .env file or provided as parameter")
```

### 3. Fixed `initiate_device_flow()` (Lines 293-304)

**Before:**
```python
scope = os.getenv("OAUTH2_SCOPE", "api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default")

if not tenant_id or not client_id:
    raise ValueError("TENANT_ID and CLIENT_ID must be set in .env file")
```

**After:**
```python
scope = os.getenv("OAUTH2_SCOPE")

if not scope:
    raise ValueError("OAUTH2_SCOPE must be set in .env file")

if not tenant_id or not client_id:
    raise ValueError("TENANT_ID and CLIENT_ID must be set in .env file")
```

### 4. Fixed `get_azure_token_info()` (Lines 694-699)

**Before:**
```python
if scope is None:
    scope = os.getenv("OAUTH2_SCOPE", "https://graph.microsoft.com/.default")
```

**After:**
```python
if scope is None:
    scope = os.getenv("OAUTH2_SCOPE")
    if not scope:
        raise ValueError("OAUTH2_SCOPE must be set in .env file or provided as parameter")
```

### 5. Fixed `test_azure_token()` (Lines 723-748)

**Before:**
```python
async def test_azure_token(api_endpoint: str = "https://graph.microsoft.com/v1.0/me",
                          scope: str = "https://graph.microsoft.com/.default") -> str:
    """
    Test the Azure token by making an authenticated API call.

    Args:
        api_endpoint: API endpoint to test (default: Microsoft Graph /me)
        scope: OAuth2 scope for the token

    Returns:
        API response or error message
    """
    try:
        # Get the token
        token_data = await get_cached_token(scope)
```

**After:**
```python
async def test_azure_token(api_endpoint: str = None,
                          scope: str = None) -> str:
    """
    Test the Azure token by making an authenticated API call.

    Args:
        api_endpoint: API endpoint to test (optional - must be provided)
        scope: OAuth2 scope for the token (default: from OAUTH2_SCOPE env var)

    Returns:
        API response or error message
    """
    try:
        # Validate that api_endpoint is provided
        if not api_endpoint:
            return json.dumps({
                "status": "error",
                "message": "api_endpoint parameter is required. Please provide the API endpoint URL to test."
            }, indent=2)

        # Use environment variable scope if none provided
        if scope is None:
            scope = os.getenv("OAUTH2_SCOPE")
            if not scope:
                raise ValueError("OAUTH2_SCOPE must be set in .env file or provided as parameter")

        # Get the token
        token_data = await get_cached_token(scope)
```

## What Remains Correct (Not Hardcoded)

The following values correctly use environment variables and construct URLs dynamically:

1. ✅ **Line 84**: `https://login.microsoftonline.com/{self.tenant_id}/oauth2/v2.0/token`
   - Uses `TENANT_ID` from .env

2. ✅ **Line 307**: `https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/devicecode`
   - Uses `TENANT_ID` from .env

3. ✅ **Line 345**: `https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/token`
   - Uses `TENANT_ID` from .env

These are standard Azure OAuth endpoints that are constructed from your tenant ID, not hardcoded.

## Current .env Configuration

Your .env file has:
```env
TENANT_ID=542395eb-b6df-4617-af35-11deb659df7b
CLIENT_ID=74d01a5b-d34a-40dc-b261-af2d53eab315
CLIENT_SECRET=<your-client-secret-here>
ACCESS_TOKEN_URL=https://login.microsoftonline.com/542395eb-b6df-4617-af35-11deb659df7b/oauth2/v2.0/token
OAUTH2_SCOPE=api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default
AUTH_METHOD=CLIENT_CREDENTIALS
```

## Impact

### Before
- If you didn't provide a scope parameter, the code would fall back to hardcoded values
- Different functions had different hardcoded defaults (Graph API vs Omada API)
- No way to guarantee which scope would be used

### After
- Server ALWAYS uses `OAUTH2_SCOPE` from .env file when scope is not provided as parameter
- If `OAUTH2_SCOPE` is not set in .env AND no scope parameter is provided, you get a clear error message
- Consistent behavior across all functions
- No surprises with unexpected scopes

## Error Messages

If `OAUTH2_SCOPE` is not set in .env and no scope parameter is provided, you'll see:
```
ValueError: OAUTH2_SCOPE must be set in .env file or provided as parameter
```

This makes it immediately clear what's wrong instead of silently falling back to a hardcoded value.

## Testing Recommendations

1. **Test with .env scope**:
   ```python
   # Should use OAUTH2_SCOPE=api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default from .env
   token = await get_azure_token()
   ```

2. **Test with explicit scope override**:
   ```python
   # Should use provided scope instead of .env
   token = await get_azure_token(scope="https://graph.microsoft.com/.default")
   ```

3. **Test missing OAUTH2_SCOPE**:
   ```python
   # Remove OAUTH2_SCOPE from .env temporarily
   # Should raise: ValueError: OAUTH2_SCOPE must be set in .env file or provided as parameter
   token = await get_azure_token()
   ```

## Files Modified

- `c:\Users\demoadm\Documents\Code\oauth_mcp_server\server.py`

## Benefits

1. ✅ **No hardcoded credentials or scopes** - everything comes from .env
2. ✅ **Clear error messages** - immediate feedback if configuration is missing
3. ✅ **Consistent behavior** - all functions use the same .env values
4. ✅ **Easier maintenance** - change scope in one place (.env) instead of hunting through code
5. ✅ **Better security** - no risk of accidentally committing hardcoded API scopes to git
