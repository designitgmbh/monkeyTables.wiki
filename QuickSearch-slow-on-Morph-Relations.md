Whenever you encounter that the quick search is slow on morphed relations, this is probably due to missing indexes on the relation, as morphed relations do not have foreign keys.

To fix this problem add an index over the morphed_id and morphed_type columns:
```
ALTER TABLE `barny`.`user` ADD INDEX `mk_user_usereable` (`userable_id`, `userable_type`);
```