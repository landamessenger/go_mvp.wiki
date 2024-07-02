Add the needed dependencies to your Flutter project.

```yaml
dependencies:
  go_mvp: ^14.2.0
  go_router: ^14.2.0
  object: ^1.0.4
```

## Requeriments

Before continuing you should note that `go_mvp` works with:

- `go_router`: as navigation system.

[![Pub Version](https://img.shields.io/pub/v/go_router.svg)](https://pub.dev/packages/go_router)

- `object`: allows the generation of screen states that will contain the information that the screen works with.

[![Pub Version](https://img.shields.io/pub/v/object.svg)](https://pub.dev/packages/object)

## Configuration

Add the dependency to your Flutter project.

```yaml
go_mvp:
  baseProjectFolder: 'lib'
  outputFolder: 'ui'
  modelsFile: 'data/model/generated/model.g.dart'
```

- `baseProjectFolder`: Base project directory, commonly `lib`.
- `outputFolder`: Directory where the new screens will be created.
- `modelsFile`: Path where the `object` class generation file is located.

## Create new screens

Run this command for creating new screens:

```bash
dart run go_mvp:create_screen other_screen
```