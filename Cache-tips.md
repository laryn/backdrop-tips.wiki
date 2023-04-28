Clear cache for a collection of nodes, [example](https://github.com/backdrop/backdrop/commit/28722ccab5a8e20a62d9e1eff64e537df839f29d) from the Book module:

```
    // Get all nodes that are part of this book and flush their caches.
    $affected_nids = db_query("SELECT nid FROM {book} WHERE bid = :bid", array(
      ':bid' => $node->book['bid'],
    ))->fetchAllAssoc('nid');
    entity_get_controller('node')->resetCache(array_keys($affected_nids));
```