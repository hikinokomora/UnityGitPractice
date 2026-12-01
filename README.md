# UnityGitPractice

Учебный Unity-проект для практического задания по Git и GitHub.

## Состав сцены

`Assets/Scenes/MainScene.unity`:

- Main Camera;
- Directional Light;
- Ground — плоскость 20 × 20, материал `Assets/Materials/GroundMat.mat`;
- Box — оранжевый куб 1.5 × 1.5 × 1.5, повёрнут на 45°, материал `Assets/Materials/BoxMat.mat`;
- Ball — красная сфера, материал `Assets/Materials/BallMat.mat`.

Материалы лежат в `Assets/Materials/`.

## Настройки проекта

- Asset Serialization Mode = Force Text;
- Version Control Mode = Visible Meta Files.

Сцены и префабы хранятся в текстовом YAML, `.meta`-файлы коммитятся вместе с ассетами.

## Как проверить

1. Открыть проект в Unity 6000.6.7f1.
2. Открыть `Assets/Scenes/MainScene.unity`.
3. Убедиться, что Box и Ball стоят на полу и не пересекаются.
4. Проверить, что в консоли нет ошибок.
