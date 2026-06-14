Creating binds is simple, however you must ensure the JSON parses correctly. Here is an example:

```
    {
      roblox_group_id: 111111,
      rank_map: {
        1=> { discourse_group: "group_rank_1", title: "Member" },
        2 => { discourse_group: "group_rank_2", title: nil },
        3 => { discourse_group: nil, title "Rank 3" }
      }
    },
    {
      roblox_group_id: 222222,
      rank_map: {
        1=> { discourse_group: "group_rank_1", title: "Member" },
        2 => { discourse_group: "group_rank_2", title: nil },
        3 => { discourse_group: nil, title "Rank 3" }
      }
    }
```