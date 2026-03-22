This guide explains how to view and copy cookies from your own browser to allow authenticated downloads on sites like archive


## Method 1: Using JavaScript (Console)

You can quickly view cookies using:

```javascript
document.cookie
````

> Note: This only shows cookies accessible via JavaScript (not HttpOnly cookies) if it fails by using this method please proceed with the other ones.


---

## Method 2: Copy Cookies as a Header (Recommended)

You can also copy cookies in request format:

### Steps (Chrome / Edge)

1. Open DevTools (`F12`)
2. Go to the **Network** tab
3. Reload the page
4. Click on any request
5. Go to **Headers**
6. Find:
```

Cookie:

```
7. Copy the entire cookie string

Example:
```

sessionid=abc123; userid=456; token=xyz789

````

---

## Method 3: Using Browser Developer Tools 

### Google Chrome / Microsoft Edge

1. Open the website you want to inspect.
2. Press `F12` or `Ctrl + Shift + I` to open Developer Tools.
3. Go to the **Application** tab.
4. In the left sidebar, expand:
```

Storage → Cookies

```
5. Click on the domain you want. in the case of archive, it would be https://archive.com
6. You will see a table with cookies:
- Name
- Value
- Domain
- Path
- Expiration
7. Right-click → **Copy** or manually copy the values you need. they should be on the following format

```cookie-key= cookie-value; another-cookie= cookie-value; ```

---

### Mozilla Firefox

1. Open the website.
2. Press `F12` or `Ctrl + Shift + I`.
3. Go to the **Storage** tab.
4. Expand:
```

Cookies

```
5. Select the domain.
6. View and copy cookie values as needed.

---



## ⚠️ Important Notes

* **HttpOnly cookies** cannot be accessed via JavaScript
* Some cookies are **secure and encrypted**
* Cookies may expire or change frequently
* Always handle cookies securely and avoid exposing them publicly



