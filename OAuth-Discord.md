# OAuth Discord

Configuration Discord, which is based on OAuth2. For additional Discord specific values, please see their [documentation](https://discord.com/developers/docs/topics/oauth2). 

```js
discord: {
  clientId: '',
  redirectUri: '',
  name: 'discord',
  url: '/auth/discord',
  authorizationEndpoint: 'https://discord.com/api/oauth2/authorize',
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
 - [Discord OAuth2](https://discord.com/developers/docs/topics/oauth2)