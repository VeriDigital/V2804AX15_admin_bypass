# V2804AX15_admin_bypass
VSOL - GPON-ONT-V2804AX15 Admin Menu Bypass for user

This JavaScript snippet enables bypassing restricted user menus by force-loading the full admin sidebar in web-based device management panels.  
It dynamically loads the admin menu, applies necessary language translations by asynchronously fetching language files, and correctly handles page content loading with smooth animations.

---

## Features

- Forces admin sidebar rendering regardless of user privileges  
- Asynchronously loads and applies language packs for menu translation  
- Supports both horizontal and vertical sidebar layouts  
- Uses native page transition animations for seamless user experience  
- Handles repeated script loading and prevents conflicts  
- Automatically activates the first menu item on load

---

## Usage

Paste the following script into the browser console on the target web interface, or inject it via browser extension (e.g. Tampermonkey):

```js
(async function () {
    console.log("🚀 Bypass started...");

    // Clear existing sidebar
    $("#accordionSidebar").empty();

    // Determine sidebar layout
    let sidebar_init_method = NEWWEB_Siderbar_init;
    if (is_horizontal_menu() == "1") {
        sidebar_init_method = horizontal_menu_init;
    }

    // Load full admin sidebar without blacklist
    sidebar_blacklist(Admin_Sidebar, "");
    sidebar_init_method(Admin_Sidebar);

    // Wait for language pack and get_word function
    const waitUntil = (condFn, timeout = 3000) => new Promise((resolve, reject) => {
        const start = Date.now();
        (function check() {
            if (condFn()) return resolve();
            if (Date.now() - start > timeout) return reject("Timeout waiting for get_word");
            setTimeout(check, 100);
        })();
    });

    try {
        await $.getScript("/js/LANG_new_en.js");
        await waitUntil(() => typeof get_word === "function");
        console.log("✅ Language pack loaded.");
    } catch (e) {
        console.warn("⚠️ Language pack failed to load:", e);
    }

    // Translate sidebar menu items
    if (typeof get_word === "function") {
        $(".lang").each(function () {
            const key = $(this).attr("key");
            const val = get_word(key) || key;
            $(this).text(val);
        });
    }

    // Activate sidebar menu clicks with proper page loading
    function activateSidebarCorrectly() {
        if ($("meta[name='is_horizontal_menu']").attr("content") == "1") {
            $(".sidebar_tag").off("click").on("click", function () {
                $("#horizontal_sidebar").find(".horizontal_level_1_select").removeClass("horizontal_level_1_select");
                $("#horizontal_sidebar").find(".horizontal_level_2_select").removeClass("horizontal_level_2_select");

                const p = $(this).parents("li");
                p.eq(0).addClass("horizontal_level_2_select");
                p.eq(1).addClass("horizontal_level_1_select");

                const js_file = $(this).attr("js");
                load_js_page("js/" + js_file);
            });

            open_first_page_horizontal();
        } else {
            $(".sidebar_tag").off("click").on("click", function () {
                $("#accordionSidebar").find(".active").removeClass("active");
                $(this).addClass("active");
                const p = $(this).parents("li").eq(0);
                p.addClass("active");

                const js_file = $(this).attr("js");
                load_js_page("js/" + js_file);
            });

            open_first_page();
        }
    }

    activateSidebarCorrectly();

    console.log("🎉 Admin bypass completed.");
})();
```

## Notes
- This script assumes jQuery is available globally as $.
- Adjust language file path (/js/LANG_new_en.js) as necessary for your target environment.
- Designed for web device management interfaces that use the load_js_page system for content loading and animated sidebar menus.
- Use responsibly and ensure you have proper authorization.

## License
MIT License — Free to use and modify.

## Disclaimer
This script is provided for educational and testing purposes only.
Unauthorized use on systems without explicit permission is strictly prohibited.
The author assumes no responsibility or liability for any misuse or damage caused by this script.
