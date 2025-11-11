# Token Caching Bug Fix

## Problem Description

The oauth_mcp_server had a critical bug in its token caching logic where tokens were cached without including the OAuth2 scope in the cache key. This caused the wrong token to be returned when requesting tokens for different API scopes.

### Bug Behavior

1. User requests token for scope A (e.g., `https://graph.microsoft.com/.default`)
   - Token A is fetched and cached
2. User requests token for scope B (e.g., `api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default`)
   - **BUG**: Token A is returned instead of fetching a new token for scope B
   - This causes authentication failures because Token A has the wrong audience claim

### Root Cause

The `get_cached_token()` function used a single global variable `_cached_token` to store the cached token, without considering which scope the token was for.

**Before (Buggy Code):**
```python
# Global variable - single token for ALL scopes
_cached_token = None

async def get_cached_token(scope: str = None):
    global _cached_token

    # Check if we have a valid cached token
    # BUG: Doesn't check if the cached token matches the requested scope!
    if (_cached_token and
        "expires_at" in _cached_token and
        datetime.now() < _cached_token["expires_at"]):
        return _cached_token  # Returns token regardless of scope

    # Fetch new token
    _cached_token = await oauth_client.get_access_token(scope)
    # BUG: Overwrites any previously cached token for different scope
    return _cached_token
```

### Impact

- **Authentication failures**: Functions receive tokens with incorrect audience claims
- **API errors**: Requests fail with 401 Unauthorized or invalid token errors
- **Security issue**: Could potentially expose tokens to wrong APIs (though mitigated by Azure AD token validation)

## Solution

Changed from a single cached token to a **dictionary of cached tokens keyed by scope**.

### Changes Made

#### 1. Changed Global Variable (Line 142-143)

**Before:**
```python
# Initialize OAuth2 client and cached token
_cached_token = None
```

**After:**
```python
# Initialize OAuth2 client and cached tokens (keyed by scope)
_cached_tokens = {}
```

#### 2. Updated `get_cached_token()` Function (Lines 206-266)

**Key Changes:**

1. **Cache lookup now checks scope**:
```python
# Check if we have a valid cached token FOR THIS SCOPE
if (scope in _cached_tokens and
    "expires_at" in _cached_tokens[scope] and
    datetime.now() < _cached_tokens[scope]["expires_at"]):
    logger.debug(f"Using cached token for scope: {scope} (auth_method={auth_method})")
    return _cached_tokens[scope]
```

2. **Token caching now stores by scope**:
```python
# Cache the token BY SCOPE so different scopes don't overwrite each other
_cached_tokens[scope] = await oauth_client.get_access_token(scope)
logger.info(f"New token acquired and cached via CLIENT_CREDENTIALS for scope: {scope}")
return _cached_tokens[scope]
```

#### 3. Updated `get_azure_token_info()` Function (Lines 676-711)

Added scope tracking to the response:
```python
info = {
    "auth_method": auth_method,
    "requested_scope": scope,  # NEW: Shows which scope was requested
    "token_type": token_data.get("token_type", "Bearer"),
    "expires_in": token_data.get("expires_in"),
    "expires_at": token_data.get("expires_at").isoformat() if "expires_at" in token_data else None,
    "scope": token_data.get("scope"),
    "access_token_preview": f"{token_data['access_token'][:20]}..." if "access_token" in token_data else None,
    "cached": scope in _cached_tokens  # NEW: Check if THIS scope is cached
}
```

#### 4. Updated `check_auth_config()` Function (Lines 806-819)

Now shows all cached scopes:
```python
# Check if any tokens are currently cached
config["tokens_cached_count"] = len(_cached_tokens)
config["cached_scopes"] = list(_cached_tokens.keys()) if _cached_tokens else []

# Show details for each cached token
if _cached_tokens:
    cached_details = {}
    for scope, token in _cached_tokens.items():
        if "expires_at" in token:
            cached_details[scope] = {
                "expires_at": token["expires_at"].isoformat(),
                "valid": datetime.now() < token["expires_at"]
            }
    config["cached_tokens_details"] = cached_details
```

## Verification

### Test Case 1: Different Scopes
```python
# Request token for Microsoft Graph
token1 = await get_azure_token(scope="https://graph.microsoft.com/.default")

# Request token for Omada API
token2 = await get_azure_token(scope="api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default")

# Verify they are different tokens
assert token1 != token2  # Should pass now (was failing before)
```

### Test Case 2: Cache Hit for Same Scope
```python
# Request token for Omada API
token1 = await get_azure_token(scope="api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default")

# Request same scope again - should use cache
token2 = await get_azure_token(scope="api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default")

# Verify it's the same token from cache
assert token1 == token2  # Should pass
```

### Test Case 3: Multiple Scopes Cached Simultaneously
```python
# Cache tokens for multiple scopes
token_graph = await get_azure_token(scope="https://graph.microsoft.com/.default")
token_omada = await get_azure_token(scope="api://08eeb6a4-4aee-406f-baa5-4922993f09f3/.default")

# Check cache status
config = await check_auth_config()
# Should show: "tokens_cached_count": 2
# Should show: "cached_scopes": ["https://graph.microsoft.com/.default", "api://..."]
```

## Benefits of the Fix

1. ✅ **Correct token for each scope**: Each API gets the token with the correct audience claim
2. ✅ **Multiple cached tokens**: Can cache tokens for different scopes simultaneously
3. ✅ **Better performance**: Doesn't need to re-fetch tokens when switching between scopes
4. ✅ **Improved logging**: Log messages now show which scope is being used
5. ✅ **Better diagnostics**: `check_auth_config()` now shows all cached scopes

## Files Modified

- `c:\Users\demoadm\Documents\Code\oauth_mcp_server\server.py`

## Migration Notes

### Breaking Changes
None. The API remains the same - callers don't need to change their code.

### Behavior Changes
- **Before**: Requesting a token for a new scope would invalidate the cache for all scopes
- **After**: Each scope has its own cache entry that doesn't affect other scopes

### Performance Impact
- Slightly increased memory usage (one token per scope instead of one total)
- Improved performance when switching between scopes (no re-fetch needed)

## Testing Recommendations

1. **Clear Cache Test**: Restart the server to clear all cached tokens
2. **Multiple Scope Test**: Request tokens for 2-3 different scopes in sequence
3. **Cache Verification**: Use `get_azure_token_info()` to verify each token is for the correct scope
4. **Token Validation**: Decode the JWT tokens and verify the `aud` (audience) claim matches the requested scope
5. **Expiry Test**: Wait for a token to expire and verify it's re-fetched correctly

## Additional Notes

- This bug only affected CLIENT_CREDENTIALS flow (app-only authentication)
- DEVICE_CODE flow was not affected since it doesn't use caching
- The fix maintains backward compatibility with existing code
