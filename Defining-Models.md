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
@Entity({
  name: "articles",
  timestamps: true,
})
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
@Entity({
  name: "articles",
  timestamps: true,
})
export class Article extends DenoDB.Model {
  ...
  @PrimaryColumn({ type: DenoDB.DataTypes.INTEGER, autoIncrement: true })
  declare public id: number;
}
```

## Relationship

### BelongsTo

### OneToOne

### ManyToMany