# Installation

```bash
$ npm install @nestjs!/prisma
```

# Usage

[Import Module](#import-module)

[Models](#model)

[Fields](#fields)

[Relationships](#relationships)

[Enums](#enums)

[Composite Types](#composite-types)

[Blocks](#blocks)

## Import Module

Once the installation process is complete, we can import the `PrismaModule` into the root `AppModule`.

`app.module.ts`
```typescript
import { Module } from '@nestjs/common';
import { PrismaModule} from '@nestjs!/prisma';

@Module({
  imports: [
    PrismaModule.forRoot({
      autoSchemaFile: join(process.cwd(), 'prisma/schema.prisma'),
      datasource: {
        provider: 'mongodb',
        url: 'env("DATABASE_URL")'
      },
      generators: [
        {
          name: 'client',
          provider: 'prisma-client-js'
        }
      ],
      include: [join(process.cwd(), 'prisma/schema2.prisma')] // other files to include in the generated schema
    }),
  ],
})
export class AppModule {}
```

## Models

`comment.entity.ts`
```typescript
import { Model } from '@nestjs!/prisma';

@Model()
export class Comment {
  // Fields
}
```

`schema.prisma`
```prisma
model Comment {
  // Fields
}
```

`Model(name?, blocks?, options?)`:
- `name` for set a different name instead of class name.
- `blocks` got [Blocks](#blocks) for more information.
- `options` currently, it only has one parameter `comment` for add a description text.

## Fields

`comment.entity.ts`
```typescript
import { Model, Field } from '@nestjs!/prisma';

@Model()
export class Comment {
  @Field(String(Id, Default('auto()'), Map('_id'), Db.ObjectId))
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
- `type` is the structure that allows set the type and modifiers. See [Refract Modifiers](https://github.com/cwqt/refract#modifiers) for more information.
- `typeFunc` allow set type throw a callback function that recieves the passed class as Enum or Type. See [Enums](#enums) and [Composite Types](#composite-types) for more information.
- `options` currently, it only `comment` and `name` for add a description text and set a name different from the parameter one.

## Relationships