# TODO: Fix API Errors in anime.html

## Problem Identified
The Jikan API (api.jikan.moe) errors are caused by:
1. No rate limiting handling - API has 3 requests/second limit
2. No retry logic when API returns 429 (Too Many Requests)
3. Insufficient error handling for API failures

## Plan
1. Add retry logic with exponential backoff for API calls
2. Add rate limit detection and automatic retry
3. Improve error handling to show user-friendly messages
4. Add loading state management to prevent duplicate requests

## Implementation Steps
- [x] 1. Add API helper function with retry logic
- [x] 2. Add error display in UI
- [x] 3. Update fetchData to use new API helper
- [x] 4. Test the implementation

