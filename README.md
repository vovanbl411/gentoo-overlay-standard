# Gentoo Overlay Standard

Общие правила сопровождения Gentoo-оверлеев `vovanbl411` помогают проверить,
откуда взялись исходники пакета, что именно проверено и какое обновление
готово к ревью. Каждый оверлей сохраняет свои правила упаковки и инструменты.

Действует [Gentoo Overlay Standard v0.3][v03]. [Проект v0.4](STANDARD.md)
подготовлен для утверждения владельцем.

- [Практическое руководство](docs/update-workflow-reference.md) показывает,
  как обновление доходит от выбора источника до ручного слияния.
- [Шаблоны](templates/README.md) помогают описать установку, проверки и
  сопровождение. [Чек-лист внедрения](templates/adoption-checklist.md)
  помогает сверить конкретную ревизию оверлея с проектом v0.4.
- [Аудиты и эксперименты](audits/) содержат исторические наблюдения по
  указанным в них ревизиям. Начните с [базового аудита][baseline] или
  [эксперимента с расположением тестов](audits/test-layout.md).
- [AGENTS.md](AGENTS.md) описывает правила работы с этим репозиторием.

[reviewed]: https://github.com/vovanbl411/gentoo-overlay-standard/commit/79007fed7f9b9418a37023ea98b18d5624041e77
[baseline]: https://github.com/vovanbl411/gentoo-overlay-standard/blob/638130a268da300cda9cd5ac3abb6e053691b409/audits/baseline.md

[v03]: https://github.com/vovanbl411/gentoo-overlay-standard/blob/ae8680a9a0c5a32a6e50a46ea6324d96c3993e98/STANDARD.md
