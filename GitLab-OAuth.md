Configuration Discord, which is based on OAuth2. For additional Discord specific values, please see their [documentation](https://docs.gitlab.com/ee/api/oauth2.html). 

```js
gitlab: {
  clientId: '',
  redirectUri: '',
  name: 'gitlab',
  url: '/auth/gitlab',
  authorizationEndpoint: 'https://gitlab.example.com/oauth/authorize',
  requiredUrlParams: ['display', 'scope'],
  scope: [],
  scopeDelimiter: ',',
  display: 'popup',
  oauthType: '2.0',
  popupOptions: { width: 580, height: 700 }
}
```

## References

 - [Vue Authenticate Provider Configuration](https://github.com/ajmas/vue-authenticate/blob/master/docs/providers.md)
 - [Discord OAuth2](https://docs.gitlab.com/ee/api/oauth2.html)