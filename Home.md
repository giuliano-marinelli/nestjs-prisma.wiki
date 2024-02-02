# Installation

```bash
$ npm install @nestjs!/prisma
```

# Usage

[Import Module](#import-module)

[Models](#models)

[Fields](#fields)

[Relationships](#relationships)

[Enums](#enums)

[Composite Types](#composite-types)

[Blocks](#blocks)

## Import Module

Once the installation process is complete, we can import the `PrismaModule` into the root `AppModule`.

`app.module.ts`

```typescript
import { Module } from "@nestjs/common";
import { PrismaModule } from "@nestjs!/prisma";

@Module({
  imports: [
    PrismaModule.forRoot({
      // path where the prisma schema will be generated
      autoSchemaFile: join(process.cwd(), "prisma/schema.prisma"),
      datasource: {
        provider: "mongodb",
        url: 'env("DATABASE_URL")',
      },
      generators: [
        {
          name: "client",
          provider: "prisma-client-js",
        },
      ],
      // other files to include in the generated schema
      include: [join(process.cwd(), "prisma/schema-extra.prisma")],
    }),
  ],
})
export class AppModule {}
```

## Models

`comment.entity.ts`

```typescript
import { Model } from "@nestjs!/prisma";

@Model()
export class Comment {
  // fields
}
```

`schema.prisma`

```prisma
model Comment {
  // fields
}
```

`Model(name?, blocks?, options?)`:

- `name` for set a different name instead of class name.
- `blocks` got [Blocks](#blocks) for more information.
- `options` currently, it only has one parameter `comment` for add a description text.

## Fields

`comment.entity.ts`

```typescript
import { Model, Field, Id, Default, Map, Mongo as Db } from "@nestjs!/prisma";

@Model()
export class Comment {
  @Field(String(Id, Default("auto()"), Map("_id"), Db.ObjectId))
  id: MongooseSchema.Types.ObjectId;

  @Field()
  title: string;

  @Field()
  content: string;
}
```

`schema.prisma`

```prisma
model Comment {
  id      String @id @default(auto()) @map("_id") @db.ObjectId
  title   String
  content String
}
```

`Field(type?, typeFunc?, options?)`:

- `type` is the structure that allows set the type and modifiers. See [Refract Modifiers](https://github.com/giuliano-marinelli/refract?tab=readme-ov-file#modifiers) for more information.
- `typeFunc` allow set type throw a callback function that receives the passed class as Enum or Type. See [Enums](#enums) and [Composite Types](#composite-types) for more information.
- `options` currently, it only `comment` and `name` for add a description text and set a name different from the parameter one.

## Relationships

`comment.entity.ts`

```typescript
import {
  Model,
  Field,
  Relation,
  Id,
  Default,
  Map,
  Mongo as Db,
} from "@nestjs!/prisma";

@Model()
export class Comment {
  @Field(String(Id, Default("auto()"), Map("_id"), Db.ObjectId))
  id: MongooseSchema.Types.ObjectId;

  @Field(String(Db.ObjectId), { name: "postId" })
  @Relation("Post", (R) => ManyToOne(R, Fields("postId"), References("id")), {
    name: "post",
  })
  post: MongooseSchema.Types.ObjectId;
}
```

`post.entity.ts`

```typescript
import {
  Model,
  Field,
  Relation,
  Id,
  Default,
  Map,
  Mongo as Db,
} from "@nestjs!/prisma";
import { Comment } from "./post.entity";

@Model()
export class Post {
  @Field(String(Id, Default("auto()"), Map("_id"), Db.ObjectId))
  id: MongooseSchema.Types.ObjectId;

  @Relation(Comment, (R) => OneToMany(R))
  comments: Comment[];
}
```

`schema.prisma`

```prisma
model Post {
  id       Int       @id @default(autoincrement())
  comments Comment[] // a post can have many comments
}

model Comment {
  id     Int
  Post   Post? @relation(fields: [postId], references: [id]) // a comment can have one post
  postId Int?
}
```

`Relation(model, relationFunc, options?)`:

- `model` can receive a class object that has `@Model` decorator or a string with the name of class, this is usefull for avoid **circular dependencies** when import entities classes. See more about it [here](https://docs.nestjs.com/fundamentals/circular-dependency) and [here](https://github.com/giuliano-marinelli/refract?tab=readme-ov-file#handling-circular-relationships)
- `relationFunc` is a callback function wich receives the correspondent model of the class|string passed and allows to stablish one of the relationships types. See [Refract Relationships](https://github.com/giuliano-marinelli/refract?tab=readme-ov-file#relationships) for more information.
- `options` currently, it only `comment` and `name` for add a description text and set a name different from the parameter one.

## Enums

`comment.entity.ts`

```typescript
import {
  Model,
  Field,
  Id,
  Default,
  Map,
  Mongo as Db,
  Unique,
  Nullable,
  registerEnum,
} from "@nestjs!/prisma";

export enum Role {
  USER = "user",
  ADMIN = "admin",
}

const RoleOptions = {
  name: "Role",
  description: "Defines wich permissions user has.",
  valuesMap: {
    USER: {
      description: "User role can access to application basic features.",
    },
    ADMIN: {
      description: "Admin role can access to all application features.",
    },
  },
};

registerEnum(Role, RoleOptions);

@Model()
export class User {
  @Field(String(Id, Default("auto()"), Map("_id"), Db.ObjectId))
  id: MongooseSchema.Types.ObjectId;

  @Field(String(Unique))
  email: string;

  @Field(String(Nullable))
  name: string;

  @Field(Role, (T) => T(Default("USER")))
  role: Role;
}
```

In the `@Field` we make use of the `typeFunc` parameter for receive the `Role` type as the argument `T` so it allows to define the type of the field as a enumarated with their correspondent modifiers. See [Refract Enums](https://github.com/giuliano-marinelli/refract?tab=readme-ov-file#enums) for more information.

`schema.prisma`

```prisma
model User {
  id    String  @id @default(auto()) @map("_id") @db.ObjectId
  email String  @unique
  name  String?
  role  Role    @default(USER)
}

enum Role {
  USER
  ADMIN
}
```

`registerEnum(enumRef, options)`:

- `enumRef` is the reference to the enum type we have defined.
- `options` are the configuration options needed for set the name and descriptions of the enumerates. See example.

## Composite Types

`product.entity.ts`

```typescript
import {
  Model,
  Field,
  Id,
  Default,
  Map,
  Mongo as Db,
  Array,
} from "@nestjs!/prisma";
import { Photo } from "./photo.type";

@Model()
export class Product {
  @Field(String(Id, Default("auto()"), Map("_id"), Db.ObjectId))
  id: MongooseSchema.Types.ObjectId;

  @Field()
  name: string;

  @Field(Photo, (T) => T(Array))
  photos: Photo[];
}
```

In the `@Field` we make use of the `typeFunc` parameter for receive the `Photo` type as the argument `T` so it allows to define the type of the field as a Composite Type with their correspondent modifiers. See [Refract Composite Types](https://github.com/giuliano-marinelli/refract?tab=readme-ov-file#composite-types) for more information.

`photo.type.ts`

```typescript
import { Type, Field } from "@nestjs!/prisma";

@Type()
export class Product {
  @Field(Int())
  height: number;

  @Field(Int())
  width: number;

  @Field()
  url: string;
}
```

`schema.prisma`

```prisma
model Product {
  id     String  @id @default(auto()) @map("_id") @db.ObjectId
  name   String
  photos Photo[]
}

type Photo {
  height Int
  width  Int
  url    String
}
```

`Type(name?, options?)`

- `name` for set a different name instead of class name.
- `options` currently, it only has one parameter `comment` for add a description text.

## Blocks

Within a `@Model` we can receive `Compound` blocks as: `@@id`, `@@unique`, `@@index`, `@@ignore`, `@@map`, `@@fulltext` that gives different modifications to the model.

`comment.entity.ts`

```typescript
import { Model, Compound } from "@nestjs!/prisma";

@Model([Compound.Map("comments")])
export class Comment {
  // fields
}
```

`schema.prisma`

```prisma
model Comment {
  @@map('comments')

  // fields
}
```
