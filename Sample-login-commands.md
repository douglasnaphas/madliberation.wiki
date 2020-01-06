This interaction worked for login.

```javascript
authData
VM54:1 Uncaught ReferenceError: authData is not defined
    at <anonymous>:1:1
(anonymous) @ VM54:1
var authData = ClientId : '6ktt0mtpks03r8sfticc3h1o6',
VM58:1 Uncaught SyntaxError: Unexpected token :
authData
VM60:1 Uncaught ReferenceError: authData is not defined
    at <anonymous>:1:1
(anonymous) @ VM60:1
var authData = { ClientId : '6ktt0mtpks03r8sfticc3h1o6', 
                AppWebDomain : 'madliberationfederated.auth.us-east-1.amazoncognito.com',
	TokenScopesArray : ['email'],
	RedirectUriSignIn : 'https://madliberationgame.com/pick-script.html',
	RedirectUriSignOut : 'https://madliberationgame.com/logout.html',
                UserPoolId : 'us-east-1_Yn89yKizn'};
undefined
authData
{ClientId: "6ktt0mtpks03r8sfticc3h1o6", AppWebDomain: "madliberationfederated.auth.us-east-1.amazoncognito.com", TokenScopesArray: Array(1), RedirectUriSignIn: "https://madliberationgame.com/pick-script.html", RedirectUriSignOut: "https://madliberationgame.com/logout.html", …}
var auth = new AmazonCognitoIdentity.CognitoAuth(authData);
undefined
auth
e {clientId: "6ktt0mtpks03r8sfticc3h1o6", appWebDomain: "madliberationfederated.auth.us-east-1.amazoncognito.com", TokenScopesArray: Array(1), RedirectUriSignIn: "https://madliberationgame.com/pick-script.html", RedirectUriSignOut: "https://madliberationgame.com/logout.html", …}IdentityProvider: undefinedRedirectUriSignIn: "https://madliberationgame.com/pick-script.html"RedirectUriSignOut: "https://madliberationgame.com/logout.html"TokenScopesArray: ["email"]advancedSecurityDataCollectionFlag: trueappWebDomain: "madliberationfederated.auth.us-east-1.amazoncognito.com"clientId: "6ktt0mtpks03r8sfticc3h1o6"responseType: "token"signInUserSession: eaccessToken: ejwtToken: "eyJraWQiOiJ1VHJ5ajVPTEVjVG16K2pSV3liWGZINTVJQmdLaTlocmt5YzVTNm9FVTNBPSIsImFsZyI6IlJTMjU2In0.eyJzdWIiOiI5OTQwNjdjZi05OWQxLTQ0ZDktYjU2Ni0yNDlkYjIxNmM0MzkiLCJldmVudF9pZCI6IjRhMGQyYTg0LWIxNjUtMTFlOC1hNzU5LTBkOGZjOGMyOWUwZSIsInRva2VuX3VzZSI6ImFjY2VzcyIsInNjb3BlIjoiYXdzLmNvZ25pdG8uc2lnbmluLnVzZXIuYWRtaW4gb3BlbmlkIHByb2ZpbGUgZW1haWwiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsImlzcyI6Imh0dHBzOlwvXC9jb2duaXRvLWlkcC51cy1lYXN0LTEuYW1hem9uYXdzLmNvbVwvdXMtZWFzdC0xX1luODl5S2l6biIsImV4cCI6MTUzNjE5NDUyMiwiaWF0IjoxNTM2MTkwOTIyLCJ2ZXJzaW9uIjoyLCJqdGkiOiI3YTMxMTUwZS1lYmQ0LTQ3NmEtOTBkNi03ZjQ0NDM4Y2EzZjgiLCJjbGllbnRfaWQiOiI2a3R0MG10cGtzMDNyOHNmdGljYzNoMW82IiwidXNlcm5hbWUiOiI5OTQwNjdjZi05OWQxLTQ0ZDktYjU2Ni0yNDlkYjIxNmM0MzkifQ.Z2v6gWVBqwgBrkm8teDKrgrjjj2ArtDe_DAxSI5XrfQJaczD-gLRixThQ-JVn4_CDpuh3OGfZJONdxAduUOrLUBoO5E_gA5vZwoVyxAL7-MauNKjD8hAB237GvtFDm75o43ymo-4C3f7l3dpKZsrP-gdoDe9S_SjL8GSsuCwqNWRedi4l7v1zubFe2Rwy7ivhuK_A_ifvp-Dohj4IWPaI917aFEn5QdWBxe9Jupn2NQhauVVNEsTWE0x8ejUv_YRX1zdiQUfpPdEUYlvZ5xQVrvK4NoGv-eKoKfVL6PyIaTi_QfO29w_PW9_h4V_1g4BUbaO3q4HxB93Zh1d9c0pSA"payload: {}__proto__: ObjectidToken: ejwtToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0N6RnhzTHQ3NGFKcXlVPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiaTNQUVJrVHRQQ3Zyejl4eGo3dVZtQSIsInN1YiI6Ijk5NDA2N2NmLTk5ZDEtNDRkOS1iNTY2LTI0OWRiMjE2YzQzOSIsImVtYWlsX3ZlcmlmaWVkIjp0cnVlLCJpc3MiOiJodHRwczpcL1wvY29nbml0by1pZHAudXMtZWFzdC0xLmFtYXpvbmF3cy5jb21cL3VzLWVhc3QtMV9Zbjg5eUtpem4iLCJjb2duaXRvOnVzZXJuYW1lIjoiOTk0MDY3Y2YtOTlkMS00NGQ5LWI1NjYtMjQ5ZGIyMTZjNDM5IiwiYXVkIjoiNmt0dDBtdHBrczAzcjhzZnRpY2MzaDFvNiIsImV2ZW50X2lkIjoiNGEwZDJhODQtYjE2NS0xMWU4LWE3NTktMGQ4ZmM4YzI5ZTBlIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsIm5pY2tuYW1lIjoiRG91ZyBGZWQiLCJleHAiOjE1MzYxOTQ1MjIsImlhdCI6MTUzNjE5MDkyMiwiZW1haWwiOiJkb3VnbGFzbmFwaGFzQGdtYWlsLmNvbSJ9.U1b0GyCF1Zzs2GbFKYrKnSC4QvhDhaGkUs0KO9EbnurBS6ThBxnWV9rolJIuxwEiUmRwPflgxPbIChjMDKotptqblh8HT14WgyNQZwmPkz9_efLq-loT6BOIujhNYXm0m6IeZpxEIzlbpSS3pIcnsbjKEElwQb6rASzBuI1TgqxHoWHK58hodZ2XRDcKKZjqYCnYIIy4FTnoK9GRVTPSwHzGnGSW3yDWVAN9VpLkt0G38s8rkLVmw_WdZo95DkgIdp51AfTG33Ha7A7cjzv8vSMl66XgEq02bV70EysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ"payload: __proto__: Object__proto__: ObjectrefreshToken: e {refreshToken: ""}state: nulltokenScopes: e {tokenScopes: Array(1)}__proto__: Objectstorage: Storage {length: 0}userPoolId: "us-east-1_Yn89yKizn"username: undefined__proto__: ObjectcacheTokensScopes: ƒ ()clearCachedTokensScopes: ƒ ()compareSets: ƒ (e,t)constructor: ƒ e(t)createCORSRequest: ƒ (e,t)generateRandomString: ƒ (e,t)getAppWebDomain: ƒ ()getCachedSession: ƒ ()getClientId: ƒ ()getCodeQueryParameter: ƒ (e)getCognitoConstants: ƒ ()getCurrentUser: ƒ ()getFQDNSignIn: ƒ ()getFQDNSignOut: ƒ ()getHostName: ƒ (e)getLastUser: ƒ ()getQueryParameters: ƒ (e,t)getSession: ƒ ()getSignInUserSession: ƒ ()getSpaceSeperatedScopeString: ƒ ()getState: ƒ ()getTokenQueryParameter: ƒ (e)getUserContextData: ƒ ()getUsername: ƒ ()isUserSignedIn: ƒ ()launchUri: ƒ (e)makePOSTRequest: ƒ (e,t,n,s,o)onFailure: ƒ (e)onSuccessExchangeForToken: ƒ (e)onSuccessRefreshToken: ƒ (e)parseCognitoWebResponse: ƒ (e)refreshSession: ƒ (e)setState: ƒ (e)setUser: ƒ (e)setUsername: ƒ (e)signOut: ƒ ()useCodeGrantFlow: ƒ ()useImplicitFlow: ƒ ()__proto__: Object
auth.userhandler = {onSuccess: function(result) {console.log("Sign in success");},onFailure: function(err) {console.log("Sign in error: " + err);}};
{onSuccess: ƒ, onFailure: ƒ}
auth
e {clientId: "6ktt0mtpks03r8sfticc3h1o6", appWebDomain: "madliberationfederated.auth.us-east-1.amazoncognito.com", TokenScopesArray: Array(1), RedirectUriSignIn: "https://madliberationgame.com/pick-script.html", RedirectUriSignOut: "https://madliberationgame.com/logout.html", …}IdentityProvider: undefinedRedirectUriSignIn: "https://madliberationgame.com/pick-script.html"RedirectUriSignOut: "https://madliberationgame.com/logout.html"TokenScopesArray: ["email"]advancedSecurityDataCollectionFlag: trueappWebDomain: "madliberationfederated.auth.us-east-1.amazoncognito.com"clientId: "6ktt0mtpks03r8sfticc3h1o6"responseType: "token"signInUserSession: eaccessToken: ejwtToken: "eyJraWQiOiJ1VHJ5ajVPTEVjVG16K2pSV3liWGZINTVJQmdLaTlocmt5YzVTNm9FVTNBPSIsImFsZyI6IlJTMjU2In0.eyJzdWIiOiI5OTQwNjdjZi05OWQxLTQ0ZDktYjU2Ni0yNDlkYjIxNmM0MzkiLCJldmVudF9pZCI6IjRhMGQyYTg0LWIxNjUtMTFlOC1hNzU5LTBkOGZjOGMyOWUwZSIsInRva2VuX3VzZSI6ImFjY2VzcyIsInNjb3BlIjoiYXdzLmNvZ25pdG8uc2lnbmluLnVzZXIuYWRtaW4gb3BlbmlkIHByb2ZpbGUgZW1haWwiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsImlzcyI6Imh0dHBzOlwvXC9jb2duaXRvLWlkcC51cy1lYXN0LTEuYW1hem9uYXdzLmNvbVwvdXMtZWFzdC0xX1luODl5S2l6biIsImV4cCI6MTUzNjE5NDUyMiwiaWF0IjoxNTM2MTkwOTIyLCJ2ZXJzaW9uIjoyLCJqdGkiOiI3YTMxMTUwZS1lYmQ0LTQ3NmEtOTBkNi03ZjQ0NDM4Y2EzZjgiLCJjbGllbnRfaWQiOiI2a3R0MG10cGtzMDNyOHNmdGljYzNoMW82IiwidXNlcm5hbWUiOiI5OTQwNjdjZi05OWQxLTQ0ZDktYjU2Ni0yNDlkYjIxNmM0MzkifQ.Z2v6gWVBqwgBrkm8teDKrgrjjj2ArtDe_DAxSI5XrfQJaczD-gLRixThQ-JVn4_CDpuh3OGfZJONdxAduUOrLUBoO5E_gA5vZwoVyxAL7-MauNKjD8hAB237GvtFDm75o43ymo-4C3f7l3dpKZsrP-gdoDe9S_SjL8GSsuCwqNWRedi4l7v1zubFe2Rwy7ivhuK_A_ifvp-Dohj4IWPaI917aFEn5QdWBxe9Jupn2NQhauVVNEsTWE0x8ejUv_YRX1zdiQUfpPdEUYlvZ5xQVrvK4NoGv-eKoKfVL6PyIaTi_QfO29w_PW9_h4V_1g4BUbaO3q4HxB93Zh1d9c0pSA"payload: {}__proto__: ObjectidToken: e {jwtToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0…ysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ", payload: {…}}refreshToken: e {refreshToken: ""}state: nulltokenScopes: e {tokenScopes: Array(1)}__proto__: Objectstorage: Storage {length: 0}userPoolId: "us-east-1_Yn89yKizn"userhandler: {onSuccess: ƒ, onFailure: ƒ}username: undefined__proto__: Object
var curUrl = window.location.href;
undefined
curUrl
"https://madliberationgame.com/pick-script.html#id_token=eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0N6RnhzTHQ3NGFKcXlVPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiaTNQUVJrVHRQQ3Zyejl4eGo3dVZtQSIsInN1YiI6Ijk5NDA2N2NmLTk5ZDEtNDRkOS1iNTY2LTI0OWRiMjE2YzQzOSIsImVtYWlsX3ZlcmlmaWVkIjp0cnVlLCJpc3MiOiJodHRwczpcL1wvY29nbml0by1pZHAudXMtZWFzdC0xLmFtYXpvbmF3cy5jb21cL3VzLWVhc3QtMV9Zbjg5eUtpem4iLCJjb2duaXRvOnVzZXJuYW1lIjoiOTk0MDY3Y2YtOTlkMS00NGQ5LWI1NjYtMjQ5ZGIyMTZjNDM5IiwiYXVkIjoiNmt0dDBtdHBrczAzcjhzZnRpY2MzaDFvNiIsImV2ZW50X2lkIjoiNGEwZDJhODQtYjE2NS0xMWU4LWE3NTktMGQ4ZmM4YzI5ZTBlIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsIm5pY2tuYW1lIjoiRG91ZyBGZWQiLCJleHAiOjE1MzYxOTQ1MjIsImlhdCI6MTUzNjE5MDkyMiwiZW1haWwiOiJkb3VnbGFzbmFwaGFzQGdtYWlsLmNvbSJ9.U1b0GyCF1Zzs2GbFKYrKnSC4QvhDhaGkUs0KO9EbnurBS6ThBxnWV9rolJIuxwEiUmRwPflgxPbIChjMDKotptqblh8HT14WgyNQZwmPkz9_efLq-loT6BOIujhNYXm0m6IeZpxEIzlbpSS3pIcnsbjKEElwQb6rASzBuI1TgqxHoWHK58hodZ2XRDcKKZjqYCnYIIy4FTnoK9GRVTPSwHzGnGSW3yDWVAN9VpLkt0G38s8rkLVmw_WdZo95DkgIdp51AfTG33Ha7A7cjzv8vSMl66XgEq02bV70EysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ&access_token=eyJraWQiOiJ1VHJ5ajVPTEVjVG16K2pSV3liWGZINTVJQmdLaTlocmt5YzVTNm9FVTNBPSIsImFsZyI6IlJTMjU2In0.eyJzdWIiOiI5OTQwNjdjZi05OWQxLTQ0ZDktYjU2Ni0yNDlkYjIxNmM0MzkiLCJldmVudF9pZCI6IjRhMGQyYTg0LWIxNjUtMTFlOC1hNzU5LTBkOGZjOGMyOWUwZSIsInRva2VuX3VzZSI6ImFjY2VzcyIsInNjb3BlIjoiYXdzLmNvZ25pdG8uc2lnbmluLnVzZXIuYWRtaW4gb3BlbmlkIHByb2ZpbGUgZW1haWwiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsImlzcyI6Imh0dHBzOlwvXC9jb2duaXRvLWlkcC51cy1lYXN0LTEuYW1hem9uYXdzLmNvbVwvdXMtZWFzdC0xX1luODl5S2l6biIsImV4cCI6MTUzNjE5NDUyMiwiaWF0IjoxNTM2MTkwOTIyLCJ2ZXJzaW9uIjoyLCJqdGkiOiI3YTMxMTUwZS1lYmQ0LTQ3NmEtOTBkNi03ZjQ0NDM4Y2EzZjgiLCJjbGllbnRfaWQiOiI2a3R0MG10cGtzMDNyOHNmdGljYzNoMW82IiwidXNlcm5hbWUiOiI5OTQwNjdjZi05OWQxLTQ0ZDktYjU2Ni0yNDlkYjIxNmM0MzkifQ.Z2v6gWVBqwgBrkm8teDKrgrjjj2ArtDe_DAxSI5XrfQJaczD-gLRixThQ-JVn4_CDpuh3OGfZJONdxAduUOrLUBoO5E_gA5vZwoVyxAL7-MauNKjD8hAB237GvtFDm75o43ymo-4C3f7l3dpKZsrP-gdoDe9S_SjL8GSsuCwqNWRedi4l7v1zubFe2Rwy7ivhuK_A_ifvp-Dohj4IWPaI917aFEn5QdWBxe9Jupn2NQhauVVNEsTWE0x8ejUv_YRX1zdiQUfpPdEUYlvZ5xQVrvK4NoGv-eKoKfVL6PyIaTi_QfO29w_PW9_h4V_1g4BUbaO3q4HxB93Zh1d9c0pSA&expires_in=3600&token_type=Bearer"
var parsedResponse = auth.parseCognitoWebResponse(curUrl);
VM83:1 Sign in success
undefined
auth
e {clientId: "6ktt0mtpks03r8sfticc3h1o6", appWebDomain: "madliberationfederated.auth.us-east-1.amazoncognito.com", TokenScopesArray: Array(1), RedirectUriSignIn: "https://madliberationgame.com/pick-script.html", RedirectUriSignOut: "https://madliberationgame.com/logout.html", …}IdentityProvider: undefinedRedirectUriSignIn: "https://madliberationgame.com/pick-script.html"RedirectUriSignOut: "https://madliberationgame.com/logout.html"TokenScopesArray: ["email"]advancedSecurityDataCollectionFlag: trueappWebDomain: "madliberationfederated.auth.us-east-1.amazoncognito.com"clientId: "6ktt0mtpks03r8sfticc3h1o6"responseType: "token"signInUserSession: eaccessToken: e {jwtToken: "eyJraWQiOiJ1VHJ5ajVPTEVjVG16K2pSV3liWGZINTVJQmdLaT…6PyIaTi_QfO29w_PW9_h4V_1g4BUbaO3q4HxB93Zh1d9c0pSA", payload: {…}}idToken: ejwtToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0N6RnhzTHQ3NGFKcXlVPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiaTNQUVJrVHRQQ3Zyejl4eGo3dVZtQSIsInN1YiI6Ijk5NDA2N2NmLTk5ZDEtNDRkOS1iNTY2LTI0OWRiMjE2YzQzOSIsImVtYWlsX3ZlcmlmaWVkIjp0cnVlLCJpc3MiOiJodHRwczpcL1wvY29nbml0by1pZHAudXMtZWFzdC0xLmFtYXpvbmF3cy5jb21cL3VzLWVhc3QtMV9Zbjg5eUtpem4iLCJjb2duaXRvOnVzZXJuYW1lIjoiOTk0MDY3Y2YtOTlkMS00NGQ5LWI1NjYtMjQ5ZGIyMTZjNDM5IiwiYXVkIjoiNmt0dDBtdHBrczAzcjhzZnRpY2MzaDFvNiIsImV2ZW50X2lkIjoiNGEwZDJhODQtYjE2NS0xMWU4LWE3NTktMGQ4ZmM4YzI5ZTBlIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsIm5pY2tuYW1lIjoiRG91ZyBGZWQiLCJleHAiOjE1MzYxOTQ1MjIsImlhdCI6MTUzNjE5MDkyMiwiZW1haWwiOiJkb3VnbGFzbmFwaGFzQGdtYWlsLmNvbSJ9.U1b0GyCF1Zzs2GbFKYrKnSC4QvhDhaGkUs0KO9EbnurBS6ThBxnWV9rolJIuxwEiUmRwPflgxPbIChjMDKotptqblh8HT14WgyNQZwmPkz9_efLq-loT6BOIujhNYXm0m6IeZpxEIzlbpSS3pIcnsbjKEElwQb6rASzBuI1TgqxHoWHK58hodZ2XRDcKKZjqYCnYIIy4FTnoK9GRVTPSwHzGnGSW3yDWVAN9VpLkt0G38s8rkLVmw_WdZo95DkgIdp51AfTG33Ha7A7cjzv8vSMl66XgEq02bV70EysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ"payload: {}__proto__: ObjectrefreshToken: e {refreshToken: ""}state: nulltokenScopes: e {tokenScopes: Array(1)}__proto__: Objectstorage: StorageCognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.994067cf-99d1-44d9-b566-249db216c439.accessToken: "eyJraWQiOiJ1VHJ5ajVPTEVjVG16K2pSV3liWGZINTVJQmdLaTlocmt5YzVTNm9FVTNBPSIsImFsZyI6IlJTMjU2In0.eyJzdWIiOiI5OTQwNjdjZi05OWQxLTQ0ZDktYjU2Ni0yNDlkYjIxNmM0MzkiLCJldmVudF9pZCI6IjRhMGQyYTg0LWIxNjUtMTFlOC1hNzU5LTBkOGZjOGMyOWUwZSIsInRva2VuX3VzZSI6ImFjY2VzcyIsInNjb3BlIjoiYXdzLmNvZ25pdG8uc2lnbmluLnVzZXIuYWRtaW4gb3BlbmlkIHByb2ZpbGUgZW1haWwiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsImlzcyI6Imh0dHBzOlwvXC9jb2duaXRvLWlkcC51cy1lYXN0LTEuYW1hem9uYXdzLmNvbVwvdXMtZWFzdC0xX1luODl5S2l6biIsImV4cCI6MTUzNjE5NDUyMiwiaWF0IjoxNTM2MTkwOTIyLCJ2ZXJzaW9uIjoyLCJqdGkiOiI3YTMxMTUwZS1lYmQ0LTQ3NmEtOTBkNi03ZjQ0NDM4Y2EzZjgiLCJjbGllbnRfaWQiOiI2a3R0MG10cGtzMDNyOHNmdGljYzNoMW82IiwidXNlcm5hbWUiOiI5OTQwNjdjZi05OWQxLTQ0ZDktYjU2Ni0yNDlkYjIxNmM0MzkifQ.Z2v6gWVBqwgBrkm8teDKrgrjjj2ArtDe_DAxSI5XrfQJaczD-gLRixThQ-JVn4_CDpuh3OGfZJONdxAduUOrLUBoO5E_gA5vZwoVyxAL7-MauNKjD8hAB237GvtFDm75o43ymo-4C3f7l3dpKZsrP-gdoDe9S_SjL8GSsuCwqNWRedi4l7v1zubFe2Rwy7ivhuK_A_ifvp-Dohj4IWPaI917aFEn5QdWBxe9Jupn2NQhauVVNEsTWE0x8ejUv_YRX1zdiQUfpPdEUYlvZ5xQVrvK4NoGv-eKoKfVL6PyIaTi_QfO29w_PW9_h4V_1g4BUbaO3q4HxB93Zh1d9c0pSA"CognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.994067cf-99d1-44d9-b566-249db216c439.idToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0N6RnhzTHQ3NGFKcXlVPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiaTNQUVJrVHRQQ3Zyejl4eGo3dVZtQSIsInN1YiI6Ijk5NDA2N2NmLTk5ZDEtNDRkOS1iNTY2LTI0OWRiMjE2YzQzOSIsImVtYWlsX3ZlcmlmaWVkIjp0cnVlLCJpc3MiOiJodHRwczpcL1wvY29nbml0by1pZHAudXMtZWFzdC0xLmFtYXpvbmF3cy5jb21cL3VzLWVhc3QtMV9Zbjg5eUtpem4iLCJjb2duaXRvOnVzZXJuYW1lIjoiOTk0MDY3Y2YtOTlkMS00NGQ5LWI1NjYtMjQ5ZGIyMTZjNDM5IiwiYXVkIjoiNmt0dDBtdHBrczAzcjhzZnRpY2MzaDFvNiIsImV2ZW50X2lkIjoiNGEwZDJhODQtYjE2NS0xMWU4LWE3NTktMGQ4ZmM4YzI5ZTBlIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsIm5pY2tuYW1lIjoiRG91ZyBGZWQiLCJleHAiOjE1MzYxOTQ1MjIsImlhdCI6MTUzNjE5MDkyMiwiZW1haWwiOiJkb3VnbGFzbmFwaGFzQGdtYWlsLmNvbSJ9.U1b0GyCF1Zzs2GbFKYrKnSC4QvhDhaGkUs0KO9EbnurBS6ThBxnWV9rolJIuxwEiUmRwPflgxPbIChjMDKotptqblh8HT14WgyNQZwmPkz9_efLq-loT6BOIujhNYXm0m6IeZpxEIzlbpSS3pIcnsbjKEElwQb6rASzBuI1TgqxHoWHK58hodZ2XRDcKKZjqYCnYIIy4FTnoK9GRVTPSwHzGnGSW3yDWVAN9VpLkt0G38s8rkLVmw_WdZo95DkgIdp51AfTG33Ha7A7cjzv8vSMl66XgEq02bV70EysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ"CognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.994067cf-99d1-44d9-b566-249db216c439.refreshToken: ""CognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.994067cf-99d1-44d9-b566-249db216c439.tokenScopesString: "email"CognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.LastAuthUser: "994067cf-99d1-44d9-b566-249db216c439"length: 5__proto__: StorageuserPoolId: "us-east-1_Yn89yKizn"userhandler: {onSuccess: ƒ, onFailure: ƒ}username: "994067cf-99d1-44d9-b566-249db216c439"__proto__: Object
auth.getLastUser();
"994067cf-99d1-44d9-b566-249db216c439"
auth.getUsername();
"994067cf-99d1-44d9-b566-249db216c439"
auth.getCurrentUser();
"994067cf-99d1-44d9-b566-249db216c439"
auth.storage
Storage {CognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.994067cf-99d1-44d9-b566-249db216c439.accessToken: "eyJraWQiOiJ1VHJ5ajVPTEVjVG16K2pSV3liWGZINTVJQmdLaT…6PyIaTi_QfO29w_PW9_h4V_1g4BUbaO3q4HxB93Zh1d9c0pSA", CognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.994067cf-99d1-44d9-b566-249db216c439.idToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0…ysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ", CognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.994067cf-99d1-44d9-b566-249db216c439.refreshToken: "", CognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.994067cf-99d1-44d9-b566-249db216c439.tokenScopesString: "email", CognitoIdentityServiceProvider.6ktt0mtpks03r8sfticc3h1o6.LastAuthUser: "994067cf-99d1-44d9-b566-249db216c439", …}
auth.signInUserSession.idToken
e {jwtToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0…ysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ", payload: {…}}jwtToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0N6RnhzTHQ3NGFKcXlVPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiaTNQUVJrVHRQQ3Zyejl4eGo3dVZtQSIsInN1YiI6Ijk5NDA2N2NmLTk5ZDEtNDRkOS1iNTY2LTI0OWRiMjE2YzQzOSIsImVtYWlsX3ZlcmlmaWVkIjp0cnVlLCJpc3MiOiJodHRwczpcL1wvY29nbml0by1pZHAudXMtZWFzdC0xLmFtYXpvbmF3cy5jb21cL3VzLWVhc3QtMV9Zbjg5eUtpem4iLCJjb2duaXRvOnVzZXJuYW1lIjoiOTk0MDY3Y2YtOTlkMS00NGQ5LWI1NjYtMjQ5ZGIyMTZjNDM5IiwiYXVkIjoiNmt0dDBtdHBrczAzcjhzZnRpY2MzaDFvNiIsImV2ZW50X2lkIjoiNGEwZDJhODQtYjE2NS0xMWU4LWE3NTktMGQ4ZmM4YzI5ZTBlIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsIm5pY2tuYW1lIjoiRG91ZyBGZWQiLCJleHAiOjE1MzYxOTQ1MjIsImlhdCI6MTUzNjE5MDkyMiwiZW1haWwiOiJkb3VnbGFzbmFwaGFzQGdtYWlsLmNvbSJ9.U1b0GyCF1Zzs2GbFKYrKnSC4QvhDhaGkUs0KO9EbnurBS6ThBxnWV9rolJIuxwEiUmRwPflgxPbIChjMDKotptqblh8HT14WgyNQZwmPkz9_efLq-loT6BOIujhNYXm0m6IeZpxEIzlbpSS3pIcnsbjKEElwQb6rASzBuI1TgqxHoWHK58hodZ2XRDcKKZjqYCnYIIy4FTnoK9GRVTPSwHzGnGSW3yDWVAN9VpLkt0G38s8rkLVmw_WdZo95DkgIdp51AfTG33Ha7A7cjzv8vSMl66XgEq02bV70EysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ"payload: {}__proto__: Object
auth.signInUserSession.idToken.jwtToken
"eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0N6RnhzTHQ3NGFKcXlVPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiaTNQUVJrVHRQQ3Zyejl4eGo3dVZtQSIsInN1YiI6Ijk5NDA2N2NmLTk5ZDEtNDRkOS1iNTY2LTI0OWRiMjE2YzQzOSIsImVtYWlsX3ZlcmlmaWVkIjp0cnVlLCJpc3MiOiJodHRwczpcL1wvY29nbml0by1pZHAudXMtZWFzdC0xLmFtYXpvbmF3cy5jb21cL3VzLWVhc3QtMV9Zbjg5eUtpem4iLCJjb2duaXRvOnVzZXJuYW1lIjoiOTk0MDY3Y2YtOTlkMS00NGQ5LWI1NjYtMjQ5ZGIyMTZjNDM5IiwiYXVkIjoiNmt0dDBtdHBrczAzcjhzZnRpY2MzaDFvNiIsImV2ZW50X2lkIjoiNGEwZDJhODQtYjE2NS0xMWU4LWE3NTktMGQ4ZmM4YzI5ZTBlIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsIm5pY2tuYW1lIjoiRG91ZyBGZWQiLCJleHAiOjE1MzYxOTQ1MjIsImlhdCI6MTUzNjE5MDkyMiwiZW1haWwiOiJkb3VnbGFzbmFwaGFzQGdtYWlsLmNvbSJ9.U1b0GyCF1Zzs2GbFKYrKnSC4QvhDhaGkUs0KO9EbnurBS6ThBxnWV9rolJIuxwEiUmRwPflgxPbIChjMDKotptqblh8HT14WgyNQZwmPkz9_efLq-loT6BOIujhNYXm0m6IeZpxEIzlbpSS3pIcnsbjKEElwQb6rASzBuI1TgqxHoWHK58hodZ2XRDcKKZjqYCnYIIy4FTnoK9GRVTPSwHzGnGSW3yDWVAN9VpLkt0G38s8rkLVmw_WdZo95DkgIdp51AfTG33Ha7A7cjzv8vSMl66XgEq02bV70EysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ"
var myIdToken = new AmazonCognitoIdentity.CognitoIdToken(auth.signInUserSession.idToken.jwtToken);
undefined
myIdToken
e {jwtToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0…ysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ", payload: {…}}jwtToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0N6RnhzTHQ3NGFKcXlVPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiaTNQUVJrVHRQQ3Zyejl4eGo3dVZtQSIsInN1YiI6Ijk5NDA2N2NmLTk5ZDEtNDRkOS1iNTY2LTI0OWRiMjE2YzQzOSIsImVtYWlsX3ZlcmlmaWVkIjp0cnVlLCJpc3MiOiJodHRwczpcL1wvY29nbml0by1pZHAudXMtZWFzdC0xLmFtYXpvbmF3cy5jb21cL3VzLWVhc3QtMV9Zbjg5eUtpem4iLCJjb2duaXRvOnVzZXJuYW1lIjoiOTk0MDY3Y2YtOTlkMS00NGQ5LWI1NjYtMjQ5ZGIyMTZjNDM5IiwiYXVkIjoiNmt0dDBtdHBrczAzcjhzZnRpY2MzaDFvNiIsImV2ZW50X2lkIjoiNGEwZDJhODQtYjE2NS0xMWU4LWE3NTktMGQ4ZmM4YzI5ZTBlIiwidG9rZW5fdXNlIjoiaWQiLCJhdXRoX3RpbWUiOjE1MzYxOTA5MjIsIm5pY2tuYW1lIjoiRG91ZyBGZWQiLCJleHAiOjE1MzYxOTQ1MjIsImlhdCI6MTUzNjE5MDkyMiwiZW1haWwiOiJkb3VnbGFzbmFwaGFzQGdtYWlsLmNvbSJ9.U1b0GyCF1Zzs2GbFKYrKnSC4QvhDhaGkUs0KO9EbnurBS6ThBxnWV9rolJIuxwEiUmRwPflgxPbIChjMDKotptqblh8HT14WgyNQZwmPkz9_efLq-loT6BOIujhNYXm0m6IeZpxEIzlbpSS3pIcnsbjKEElwQb6rASzBuI1TgqxHoWHK58hodZ2XRDcKKZjqYCnYIIy4FTnoK9GRVTPSwHzGnGSW3yDWVAN9VpLkt0G38s8rkLVmw_WdZo95DkgIdp51AfTG33Ha7A7cjzv8vSMl66XgEq02bV70EysO_8uMlohVNhFvui0xOAJmPbZYgn9TzHvQO6n5wEz3rRSeRQ"payload: at_hash: "i3PQRkTtPCvrz9xxj7uVmA"aud: "6ktt0mtpks03r8sfticc3h1o6"auth_time: 1536190922cognito:username: "994067cf-99d1-44d9-b566-249db216c439"email: "douglasnaphas@gmail.com"email_verified: trueevent_id: "4a0d2a84-b165-11e8-a759-0d8fc8c29e0e"exp: 1536194522iat: 1536190922iss: "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_Yn89yKizn"nickname: "Doug Fed"sub: "994067cf-99d1-44d9-b566-249db216c439"token_use: "id"__proto__: constructor: ƒ Object()hasOwnProperty: ƒ hasOwnProperty()isPrototypeOf: ƒ isPrototypeOf()propertyIsEnumerable: ƒ propertyIsEnumerable()toLocaleString: ƒ toLocaleString()toString: ƒ toString()valueOf: ƒ valueOf()__defineGetter__: ƒ __defineGetter__()__defineSetter__: ƒ __defineSetter__()__lookupGetter__: ƒ __lookupGetter__()__lookupSetter__: ƒ __lookupSetter__()get __proto__: ƒ __proto__()set __proto__: ƒ __proto__()__proto__: Object
myIdToken.payload.email
"douglasnaphas@gmail.com"
```

# Minimal set of commands
```javascript
> var authData = { ClientId : '6ktt0mtpks03r8sfticc3h1o6', 
                AppWebDomain : 'madliberationfederated.auth.us-east-1.amazoncognito.com',
	TokenScopesArray : ['email'],
	RedirectUriSignIn : 'https://madliberationgame.com/pick-script.html',
	RedirectUriSignOut : 'https://madliberationgame.com/logout.html',
                UserPoolId : 'us-east-1_Yn89yKizn'};
> var auth = new AmazonCognitoIdentity.CognitoAuth(authData);
> auth.userhandler = {onSuccess: function(result) {console.log("Sign in success");},onFailure: function(err) {console.log("Sign in error: " + err);}};
> var curUrl = window.location.href;
> var parsedResponse = auth.parseCognitoWebResponse(curUrl);
> var myIdToken = new AmazonCognitoIdentity.CognitoIdToken(auth.signInUserSession.idToken.jwtToken);
> myIdToken.payload.email
```
Output of the last command will be `"douglasnaphas@gmail.com"`.

# Interaction when no one is logged in
```javascript
var script = document.createElement('script'); script.type = 'text/javascript'; script.src = './amazon-cognito-auth.min.js'; document.head.appendChild(script);
<script type="text/javascript" src="./amazon-cognito-auth.min.js">
var authData = { ClientId : '6ktt0mtpks03r8sfticc3h1o6', 
                AppWebDomain : 'madliberationfederated.auth.us-east-1.amazoncognito.com',
	TokenScopesArray : ['email'],
	RedirectUriSignIn : 'https://madliberationgame.com/pick-script.html',
	RedirectUriSignOut : 'https://madliberationgame.com/logout.html',
                UserPoolId : 'us-east-1_Yn89yKizn'};
undefined
var auth = new AmazonCognitoIdentity.CognitoAuth(authData);
undefined
auth.userhandler = {onSuccess: function(result) {console.log("Sign in success");},onFailure: function(err) {console.log("Sign in error: " + err);}};
Object { onSuccess: onSuccess(), onFailure: onFailure() }
var curUrl = window.location.href;
undefined
var parsedResponse = auth.parseCognitoWebResponse(curUrl);
undefined
var myIdToken = new AmazonCognitoIdentity.CognitoIdToken(auth.signInUserSession.idToken.jwtToken);
undefined
myIdToken
Object { jwtToken: "", payload: {} }
myIdToken.payload
Object {  }
```

# Interaction right after successful login
When a just-issued JWT is in the URL after redirect from Cognito.
```javascript
var script = document.createElement('script'); script.type = 'text/javascript'; script.src = './amazon-cognito-auth.min.js'; document.head.appendChild(script);

<script type=​"text/​javascript" src=​"./​amazon-cognito-auth.min.js">​</script>​
var authData = { ClientId : '6ktt0mtpks03r8sfticc3h1o6', 
                AppWebDomain : 'madliberationfederated.auth.us-east-1.amazoncognito.com',
	TokenScopesArray : ['email'],
	RedirectUriSignIn : 'https://madliberationgame.com/pick-script.html',
	RedirectUriSignOut : 'https://madliberationgame.com/logout.html',
                UserPoolId : 'us-east-1_Yn89yKizn'};
undefined
var auth = new AmazonCognitoIdentity.CognitoAuth(authData);
undefined
auth.userhandler = {onSuccess: function(result) {console.log("Sign in success");},onFailure: function(err) {console.log("Sign in error: " + err);}};

{onSuccess: ƒ, onFailure: ƒ}
var curUrl = window.location.href;

undefined
var parsedResponse = auth.parseCognitoWebResponse(curUrl);

VM90:1 Sign in success
undefined
var myIdToken = new AmazonCognitoIdentity.CognitoIdToken(auth.signInUserSession.idToken.jwtToken);

undefined
myIdToken

e {jwtToken: "eyJraWQiOiJvUnFkdDJndHg4YnJFOXBZN3JkRUpqdlVqa1M4b0…cyB1vaIKqHIn52t4BCJrIfiltgbdwFqLWEi82RYhQ2WzAMCRA", payload: {…}}
myIdToken.payload

{at_hash: "AM0py_r9HrtwWKQYDj4idw", sub: "cf2d00dd-94e1-43e4-91d7-9f1ffc19634c", cognito:groups: Array(1), iss: "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_Yn89yKizn", cognito:username: "Google_108018524039397692607", …}
myIdToken.payload.email

"douglasnaphas@gmail.com"
```

# Amazon Cognito Auth Repo
The above uses [this repo](https://github.com/aws/amazon-cognito-auth-js).