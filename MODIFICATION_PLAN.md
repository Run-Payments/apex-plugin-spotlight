# APEX Spotlight Plugin - Server-Side Search Modification

## Goal
Modify the plugin to perform server-side filtering instead of client-side filtering.

## Changes Needed

### 1. JavaScript (apexspotlight.js)
- Modify input event handler to trigger AJAX on keystroke
- Add debouncing (300ms) to prevent excessive calls
- Pass search keyword via apex.server.plugin x01 parameter
- Remove client-side filtering logic

### 2. PL/SQL (apexspotlight_plg_pkg.pkb)
- Modify exec_get_data_request procedure
- Extract search keyword from apex_application.g_x01
- Make it available as :SPOTLIGHT_SEARCH bind variable

### 3. Testing
- Test with my merchant/ticket query
- Ensure ROWNUM limit works correctly
- Verify performance is good (<1 second response)

## My Use Case
Search merchants and tickets with server-side filtering.
Query returns up to 50 results based on search keyword.