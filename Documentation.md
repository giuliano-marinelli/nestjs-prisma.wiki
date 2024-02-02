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

```typescript
import { Model} from '@nestjs!/prisma';

@Model()
export class Comment {
  // Fields
}
```

```prisma
model Comment {
  // Fields
}
```

`Model(name?, blocks?, options?)`:
- `name` for set a different name instead of class name.
- `blocks` see [here](#blocks).
- `options` currently, it only has one parameter `comment` for add a description text.

