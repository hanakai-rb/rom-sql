---
chapter: SQL
title: Joins
---

To load associated relations you can simply use `join`, `left_join`, or `right_join`.

## Using joins with relations

``` ruby
class Users < ROM::Relation[:sql]
  schema(infer: true) do
    associations do
      has_many :tasks
      has_many :posts
    end
  end

  def with_tasks
    join(tasks)
  end

  def with_posts
    left_join(posts)
  end
end
```

## Using joins with explicit name and options

If you want to have more control, you can pass table name and additional options yourself:

``` ruby
class Users < ROM::Relation[:sql]
  schema(infer: true) do
    associations do
      has_many :tasks
      has_many :posts
    end
  end

  def with_tasks
    join(:tasks, id: :user_id, priority: 1)
  end

  def with_posts
    left_join(:posts, id: :user_id)
  end
end
```

## Using joins with additional options

The second option hash can be used too, if you want to provide more options:

``` ruby
class Users < ROM::Relation[:sql]
  schema(infer: true) do
    associations do
      has_many :tasks
      has_many :posts
    end
  end

  def with_tasks
    join(:tasks, { id: :user_id }, table_alias: :user_tasks)
  end

  def with_posts
    left_join(posts, { id: :user_id }, table_alias: :user_posts)
  end
end
```

## Loading an association with `wrap` or `combine`

Suppose `tasks` declares `belongs_to :user`. The task called "Review" belongs
to Jo, and "Write" has no user.

Use `wrap` when the result should contain only tasks with a matching user.
It loads both relations in one query with an inner join.

``` ruby
tasks.wrap(:user).to_a
# => [{ id: 1, user_id: 1, title: "Review", user: { id: 1, name: "Jo" } }]
```

Use `combine` when you also need the unassigned tasks. In this example it
loads the tasks first, fetches their users in a second query, and matches
the results in memory.

``` ruby
tasks.combine(:user).to_a
# => [{ id: 1, user_id: 1, title: "Review", user: { id: 1, name: "Jo" } },
#     { id: 2, user_id: nil, title: "Write", user: nil }]
```

## Learn more

Check out API docs:

* [api::rom-sql::SQL/Relation/Reading](#join)
* [api::rom-sql::SQL/Relation/Reading](#left_join)
* [api::rom-sql::SQL/Relation/Reading](#right_join)
