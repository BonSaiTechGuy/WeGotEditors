# CheapFastComps.com - Developer Handoff Document

## Table of Contents
1. Server & Infrastructure
2. Security Requirements
3. Application Architecture
4. Database Structure
5. API Integrations
6. Brand & Business Context
7. Known Issues & Roadmap

---

## Server & Infrastructure

### Production Server
- **IP:** 159.65.187.130
- **OS:** Ubuntu 22.04.5 LTS
- **Control Panel:** Hestia
- **Web Stack:**
  - Apache 2.4.66
  - Nginx 1.29.5 (reverse proxy)
  - PHP versions available: 7.4, 8.0, 8.2, 8.4
  - MariaDB 10.11.16
- **Mail:** Dovecot + Exim4

### Active Sites on Server
- cheapfastcomps.com (primary)
- wegoteditors.com
- networkcharlotte.com
- sbpta.marketing
- others

### WordPress Database
- **Database Name:** cheapfastcomps_21389
- **Table Prefix:** wp_RoAY6_

---

## Security Requirements

### CRITICAL: All Development Must Follow These Rules

Every violation is a security vulnerability. No exceptions.

### 1. PHP Output Escaping

```php
// ALWAYS escape output variables
esc_html($variable)      // For text content
esc_url($url)           // For href/src attributes
esc_attr($attribute)    // For HTML attributes

// This includes WordPress functions:
esc_url(home_url('/path'))
esc_url(admin_url('admin-ajax.php'))
esc_url(wp_login_url())
esc_html(get_post_meta($id, 'key', true))
esc_html($_GET['param'])  // After sanitizing!
```

**Rule:** Static strings are safe. Variables are NEVER safe without escaping.

### 2. Forms & Nonces

```php
// Every form needs a nonce
wp_nonce_field('unique_action_name');

// Every handler verifies it
check_ajax_referer('unique_action_name');  // AJAX
wp_verify_nonce($_POST['_wpnonce'], 'unique_action_name');  // Forms

// Sanitize ALL input
sanitize_text_field($_POST['field'])
intval($_POST['number'])
floatval($_POST['decimal'])
sanitize_textarea_field($_POST['textarea'])
```

### 3. AJAX Handler Security (Order Matters)

```php
function handle_ajax_request() {
    // Line 1: Verify nonce
    check_ajax_referer('unique_action_name');

    // Line 2: Check logged in
    if (!is_user_logged_in()) {
        wp_send_json_error('Not logged in');
    }

    // Line 3: Check role
    $user = wp_get_current_user();
    if (!in_array('reas_client', $user->roles)) {
        wp_send_json_error('Unauthorized');
    }

    // Line 4: Check ownership (if applicable)
    $post = get_post($post_id);
    if ($post->post_author != get_current_user_id()) {
        wp_send_json_error('Not your resource');
    }

    // Line 5: Sanitize input
    $value = sanitize_text_field($_POST['value']);

    // Line 6: Do the work
    // ...
}
```

### 4. JavaScript Security

```php
// AJAX setup
var ajaxurl = '<?php echo esc_url(admin_url("admin-ajax.php")); ?>';
var nonce = '<?php echo wp_create_nonce("unique_action_name"); ?>';
```

```javascript
// Use textContent, NOT innerHTML for user data
element.textContent = userData;  // ✅ Safe
element.innerHTML = userData;    // ❌ XSS vulnerability
```

### 5. Database Queries

```php
// ALWAYS use prepare()
$wpdb->query($wpdb->prepare(
    "UPDATE table SET field = %s WHERE id = %d",
    $value,
    $id
));

// NEVER do this:
$wpdb->query("UPDATE table SET field = '$value'");  // ❌ SQL injection
```

### 6. Shortcodes & Pages

```php
function my_shortcode() {
    // Line 1: Check authentication
    if (!is_user_logged_in()) {
        wp_safe_redirect(wp_login_url());
        exit;
    }

    // Line 2: Check role authorization
    $user = wp_get_current_user();
    if (!in_array('required_role', $user->roles)) {
        wp_safe_redirect(home_url());
        exit;
    }

    // Line 3: Render content
    ob_start();
    // ... HTML here ...
    return ob_get_clean();
}
```

### NEVER Do These
- ❌ `echo $_GET['anything']` or `echo $_POST['anything']`
- ❌ `$wpdb->query()` without `$wpdb->prepare()`
- ❌ `innerHTML` with user data
- ❌ Forms submitting to external URLs
- ❌ `eval()`, `base64_decode()` on user input, or `extract()`
- ❌ Disable REST API restrictions or XML-RPC blocks

---

## Application Architecture

### Plugin: Real Estate Analysis Service (real-estate-analysis-service)

#### 14 PHP Files

| File | Purpose |
|------|---------|
| reas.php | Main plugin file: CPT registration, custom roles, credit system, WooCommerce integration, AJAX handlers |
| mapbox-geocoding.php | Admin settings page + Mapbox Search Box API proxy endpoint |
| property-history.php | Property registry system, event tracking, document management, Mecklenburg GIS data fetcher |
| property-history-display.php | Timeline rendering, assessment cards, narrative display components |
| service-area-validation.php | Census.gov geocoding (fallback), service area county validation |
| place-order-form.php | Client-facing order form with Mapbox autocomplete dropdown |
| completion-form.php | Analyst comp entry form with Mapbox autocomplete, MLS upload, property history panel |
| report-view.php | Report display page with property history timeline |
| field-config.php | Field definitions for reports |
| field-renderer.php | Field rendering logic |
| dashboards.php | User dashboards |
| homepage.php | Custom homepage |
| magic-login.php | Passwordless authentication system |

### Custom User Roles
- **reas_client** — End customers who order reports
- **reas_analyst** — Staff who complete comp reports
- (Others TBD based on actual implementation)

### Custom Post Type
- Post Type: Likely `reas_report` or similar for comp reports
- Stores individual real estate analysis reports
- Tied to WooCommerce orders via credit system

### Credit System
- Integrated with WooCommerce
- Clients purchase credits
- Each report costs credits
- Order form validates credit availability before submission

---

## Database Structure

### Custom Tables

**wp_RoAY6_reas_service_areas** — Service coverage: 35 NC counties + 3 SC counties
- Stores counties where service is available
- Used for order form validation

**wp_RoAY6_reas_service_requests** — Waitlist for areas not currently served
- Captures demand for expansion

**wp_RoAY6_reas_properties** — Central property registry (NEW)
- Deduplication by address hash
- Prevents duplicate property records
- Core entity for property history tracking

**wp_RoAY6_reas_property_events** — Unified timeline (NEW)
- Stores deeds, listings, sales, assessments
- Chronological event tracking per property
- Powers property history timelines

**wp_RoAY6_reas_property_documents** — Document storage (NEW)
- Uploaded MLS sheets (PDF)
- Deed documents (PDF)
- Links documents to properties and events

**wp_RoAY6_reas_property_narratives** — AI-generated content (NEW)
- Property narratives generated from history
- Planned Claude API integration for MLS PDF extraction

---

## API Integrations

### 1. Mapbox Search Box API
- **Purpose:** Address autocomplete in order/completion forms
- **Token Storage:** WordPress option `reas_mapbox_token`
- **Proxy Endpoint:** Custom AJAX handler in mapbox-geocoding.php
- **Features:** Dropdown autocomplete, geocoding, address normalization

### 2. Census.gov Geocoding API
- **Purpose:** Fallback geocoding, county detection for service area validation
- **Public API:** No authentication required
- **Endpoint:** `https://geocoding.geo.census.gov/geocoder/locations/address`
- **Use Case:** Validates if address is within served counties

### 3. Mecklenburg County ArcGIS (GIS)
- **Purpose:** Parcel data, tax assessments, property details
- **Status:** ⚠️ NEEDS DEBUGGING — Endpoint returned 500 error
- **Action Required:** Update parcel fetch URL/endpoint configuration
- **County:** Mecklenburg County, NC (Charlotte area)

### 4. Claude API (Anthropic) — Phase 2
- **Purpose:** Extract data from uploaded MLS PDF sheets
- **Status:** Planned, not yet implemented
- **Integration Point:** property-history.php narratives system

### 5. County Deed Records — Future
- **Challenge:** No public APIs exist for NC/SC Register of Deeds offices
- **Options:** Web scraping (legally complex), manual entry, or skip
- **Status:** Deferred to later phase

### 6. GIS Layers — Future
- Topography
- Zoning overlays
- Flood zones (FEMA)
- **Status:** Planned for later phase

---

## Brand & Business Context

### Business Model

**Real Estate Comparative Market Analysis Service**

- **Target Market:** Real estate professionals, appraisers, homeowners
- **Service:** Fast, affordable comparative property analysis (comps)
- **Name suggests:** Cheap (affordable) + Fast (quick turnaround) + Comps (CMAs)

### Workflow

1. Client orders report via `place-order-form.php` (uses credits)
2. System validates service area, creates order
3. Analyst receives assignment, completes report via `completion-form.php`
4. System generates report with property history timeline
5. Client views completed report via `report-view.php`

### Geographic Coverage
- **North Carolina:** 35 counties (primary market)
- **South Carolina:** 3 counties (secondary market)
- Expansion based on waitlist demand (`reas_service_requests` table)

### ADA Compliance & Accessibility

**Status:** UNKNOWN — NEEDS AUDIT

Recommendations:
1. Conduct WCAG 2.1 AA audit on all user-facing pages
2. Priority Pages: Login, Order form, Completion form, Report view, Dashboards
3. Tools: WAVE browser extension, axe DevTools, Lighthouse, NVDA/JAWS

---

## Known Issues & Roadmap

### Critical Issues

1. **Mecklenburg ArcGIS Endpoint** — Returns 500 error
   - File: `property-history.php`
   - Action: Update endpoint URL/configuration
   - Impact: Property data fetch fails for Charlotte-area properties

### Phase 2 Features (Planned)
1. **Claude API Integration** — Extract structured data from MLS PDF uploads
2. **County Deed Record Scrapers** — No public APIs; may need manual entry
3. **GIS Layer Overlays** — Topographic, zoning, flood zone, utility easements

### Maintenance Notes
- **PHP Version:** Check compatibility with available versions (7.4, 8.0, 8.2, 8.4)
- **WooCommerce Updates:** Credit system depends on WooCommerce — test after updates
- **Mapbox Token:** Stored in `reas_mapbox_token` option — monitor API usage/billing
- **Security Patches:** Follow WordPress security updates strictly given multi-site server

---

## Quick Reference

- **Magic Login Shortcode:** `[magic_login_form]`
- **Database Prefix:** `wp_RoAY6_`
- **Service Area Counties:** 35 NC + 3 SC (stored in `reas_service_areas` table)
- **Plugin Path:** `/wp-content/plugins/real-estate-analysis-service/`

---

*Document Version: 1.0 | Last Updated: 2026-02-17 | Prepared By: Claude Code Developer Handoff*
