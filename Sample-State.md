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
        appSettingId: 1,
        dimensionIds: [1, 2, 3, ...],
        dimensionEntityIds: [1, 2, 3, ...],
        textPermissionIds: [1, 2, 3, ...],
        voicePermissionIds: [1, 2, 3, ...],
        missiveIds: [1, 2, 3, ...],
        comradeIds: [1, 2, 3, ...],
        comradeEntityIds: [1, 2, 3, ...],
        conversationIds: [1, 2, 3, ...],
        entityConversationIds: [1, 2, 3, ...],
        dimensionEntitySettingIds: [1, 2, 3, ...],
        realmEntitySettingIds: [1, 2, 3, ...],
        reactionIds: [1, 2, 3, ...]
      },
      ...
    },
    dimensions: {
      1: {
        id: 1,
        name: "Test Dimension",
        entityId: 1,
        dimensionSettingId: 1,
        roleIds: [1, 2, 3, ...],
        dimensionEntityIds: [1, 2, 3, ...],
        clusterIds: [1, 2, 3, ...],
        summonsIds: [1, 2, 3, ...],
        dimensionEntitySettingIds: [1, 2, 3, ...]
      },
      ...
    },
    roles: {
      1: {
        id: 1,
        name: "everyone",
        dimension_id: 1,
        administrator: false,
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
    loading: true/false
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