```js
{
  entities: {
    entities: {
      1: {
        id: 1,
        username: "M3L6H",
        email: "m3l6h@example.com",
        passwordDigest: "...",
        sessionToken: "...",
        status: "online",
        customStatus: "designing chaos...",
        voiceableId: null,
        textableId: 3,
        textableType: "Realm",
        privacyAndSafetyId: 1,
        appSettingId: 1
      },
      ...
    },
    dimensions: {
      1: {
        id: 1,
        name: "Test Dimension",
        entityId: 1,
        dimensionSettingId: 1
      },
      ...
    },
    clusters: {
      1: {
        id: 1,
        name: "Text Channels"
      }
    }
    realms: {
      1: {
        id: 1,
        name: "General",
        cluster_id: 1,
        topic: "General chat. Keep it friendly",
        ...
      },
      ...
    },
    dimension_entities: {
      1: {
        id: 1,
        dimension_id: 1,
        entity_id: 1,
        role_id: 1,
        nickname: "M3L6H",
        temporary: false,
        banned: false
      },
      ...
    },
    ...
  },
  ui: {
    loading: false,
    modals: {
      invite: {
        open: false
      },
      addFriend: {
        open: true
      },
      ...
    },
    ...
  },
  errors: {
    login: ["Incorrect username and/or password", ...],
    dimensionForm: ["Dimension name cannot contain restricted characters", ...],
    realmForm: ["Realm name must be shorter than 128 characters", ...],
    ...
  },
  session: {
    currentUserId: 1
  }
}
```