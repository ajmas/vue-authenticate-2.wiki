*Note: configured, but not yet tested*

Configuration GitLab, which is based on OAuth2. For additional GitLab specific values, please see their [documentation](https://docs.gitlab.com/ee/api/oauth2.html). 

*Note, if you are using a self-hosted version of GitLab, then you you should adjust the URL for `authorizationEndpoint` as
appropriate.*

Adjust scope values according to your needs

```js
gitlab: {
  clientId: '',
  redirectUri: '',
  name: 'gitlab',
  url: '/auth/gitlab',
  authorizationEndpoint: 'https://gitlab.com/oauth/authorize',
  requiredUrlParams: ['display', 'scope'],
  scope: ['read_user', 'profile'],
  scopeDelimiter: '',
  display: 'popup',
  oauthType: '2.0',
  popupOptions: { width: 580, height: 700 }
}
```

## References

 - [Vue Authenticate Provider Configuration](https://github.com/ajmas/vue-authenticate/blob/master/docs/providers.md)
 - [GitLab OAuth2](https://docs.gitlab.com/ee/api/oauth2.html)