# Security Patch Notes

Recommended hardening for Elite Auctions. Review each item against the actual code before merging.

## 1. Parameterised SQL queries (SQL injection)
Never build SQL with string concatenation.
```csharp
// Before
var cmd = new SqlCommand("SELECT * FROM Users WHERE Username='" + user + "'", conn);

// After
var cmd = new SqlCommand("SELECT * FROM Users WHERE Username=@u", conn);
cmd.Parameters.AddWithValue("@u", user);
```

## 2. Password hashing
Store salted hashes, never plain text.
```csharp
string hash = BCrypt.Net.BCrypt.HashPassword(password);
bool ok = BCrypt.Net.BCrypt.Verify(password, storedHash);
```

## 3. Output encoding (XSS)
```csharp
lblName.Text = Server.HtmlEncode(name);
```
Enable request validation in `Web.config`: `<pages validateRequest="true" />`.

## 4. Authorization
Restrict admin pages in `Web.config`:
```xml
<location path="Admin.aspx">
  <system.web>
    <authorization>
      <allow roles="Admin" />
      <deny users="*" />
    </authorization>
  </system.web>
</location>
```
Also check the role server-side in `Page_Load`.

## 5. Session and cookie settings
```xml
<httpCookies httpOnlyCookies="true" requireSSL="true" />
<authentication mode="Forms">
  <forms requireSSL="true" slidingExpiration="true" timeout="20" />
</authentication>
```

## 6. CSRF / ViewState
```xml
<pages enableViewStateMac="true" viewStateEncryptionMode="Always" />
```

## 7. Error handling and headers
```xml
<customErrors mode="RemoteOnly" defaultRedirect="~/Error.aspx" />
<compilation debug="false" />
<httpRuntime enableVersionHeader="false" />
<system.webServer>
  <httpProtocol>
    <customHeaders>
      <remove name="X-Powered-By" />
      <add name="X-Content-Type-Options" value="nosniff" />
      <add name="X-Frame-Options" value="SAMEORIGIN" />
    </customHeaders>
  </httpProtocol>
</system.webServer>
```

## 8. Secrets
Keep connection strings and keys out of Git. Use `Web.Release.config` transforms or environment/secret stores, and rotate any secret that was already committed.

## 9. Bid integrity
Validate every bid server-side (amount, budget, auction status) and wrap the bid update in a transaction to prevent race conditions.

## 10. Dependencies
Update NuGet packages and the JavaScript libraries in `/Scripts` to current patched versions.
