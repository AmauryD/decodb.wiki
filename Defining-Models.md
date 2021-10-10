# Defining Models

## Entity

Models are decorated with the `@Entity` decorator.

- options
  - name: [will set table property](https://eveningkid.com/denodb-docs/docs/guides/create-models#set-your-table-name)
  - timestamps (optional): [will set timestamps property](https://eveningkid.com/denodb-docs/docs/guides/create-models#add-timestamp-default-fields)


```ts
@Entity({
  name: "articles",
  timestamps: true,
})
export class Article extends DenoDB.Model {
  // ...
}
```

## Column

Columns are decorated with the Column Decorator.

`@Column` Takes the same options as [described here](https://eveningkid.com/denodb-docs/docs/api/field-descriptors).

- options
  - type: string
  - default (optional): unknown
  - as (optional): string
  - unique (optional): boolean
  - autoIncrement (optional): boolean
  - allowNull (optional): boolean
  - precision (optional): number
  - scale (optional): number
  - values (optional): unknown[]
  - comment (optional): string;
  - primaryKey (optional): boolean
  - length (optional): number

```ts
@Entity("articles")
export class Article extends DenoDB.Model {
  @Column({
    type: DenoDB.DataTypes.STRING,
    default: "bonjour",
    allowNull: true,
    unique: true,
  })
  declare public name: string;
}
```

### PrimaryColumn

Same as above, but `primaryKey` option is always true.

```ts
@Entity("articles")
export class Article extends DenoDB.Model {
  ...
  @PrimaryColumn({ type: DenoDB.DataTypes.INTEGER, autoIncrement: true })
  declare public id: number;
}
```

## Relationships

### BelongsTo

Add `@BelongsTo` to relation property.

- arguments
  - arg1 : The other Model
  - arg2 : The inverse property name
  - arg3 (optional) : foreignKey options

```ts
@Entity("comments")
export class Comment extends DenoDB.Model {
  // Article equals the relation Model and "comments" is the inverse key of this model.
  @BelongsTo(() => Article, "comments")
  declare public static article: () => Promise<Article>;
}
```

The inverse side will be automaticaly populated, you just have to declare in order to keep Type completion.
```ts
@Entity("articles")
export class Article extends DenoDB.Model {
  // ...
  declare public static comments: () => Promise<Comment[]>;
}
```

The following code will be generated for the property : 
```ts
function() {
  return this.<OneToOne | ManyToMany | BelongsTo>(<inverseEntity>);
}
```

### Overriding

You can override the default bahavior of the relation.

```ts
@Entity("articles")
export class Article extends DenoDB.Model {
  // ...
  public static comments() {
    console.log("fetching relation");
    return this.hasMany(Comment);
  }
}
```

### OneToOne

```ts
@Entity("users")
export class User extends DenoDB.Model {
  @OneToOne(() => File, "userAvatar")
  declare public static avatar: () => Promise<File>;
}
```

```ts
@Entity("files")
export class File extends DenoDB.Model {
  declare public static userAvatar: () => Promise<User>;
}
```

### ManyToMany

NOTE : There is actually no way to get the generated Pivot table, it will be done in future release.

```ts
@Entity("users")
export class User extends DenoDB.Model {
  @ManyToMany(() => Article, "writers")
  declare public static articles: () => Promise<Article[]>;
}
```

```ts
@Entity("articles")
export class Article extends DenoDB.Model {
  declare public static writers: () => Promise<User[]>;
}
```