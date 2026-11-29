# Gentoo Overlay Standard

Общие правила сопровождения Gentoo-оверлеев `vovanbl411` помогают проверить,
откуда взялись исходники пакета, что именно проверено и какое обновление
готово к ревью. Каждый оверлей сохраняет свои правила упаковки и инструменты.

Действует [Gentoo Overlay Standard v0.3](STANDARD.md).

- [Практическое руководство](docs/update-workflow-reference.md) показывает,
  как обновление доходит от выбора источника до ручного слияния.
- [Шаблоны](templates/README.md) помогают описать установку, проверки и
  сопровождение. [Чек-лист внедрения](templates/adoption-checklist.md)
  помогает сверить конкретную ревизию оверлея со стандартом v0.3.
- [Аудиты и эксперименты](audits/) содержат исторические наблюдения по
  указанным в них ревизиям. Начните с [базового аудита][baseline] или
  [эксперимента с расположением тестов](audits/test-layout.md).
- [AGENTS.md](AGENTS.md) описывает правила работы с этим репозиторием.

[reviewed]: https://github.com/vovanbl411/gentoo-overlay-standard/commit/79007fed7f9b9418a37023ea98b18d5624041e77
[baseline]: https://github.com/vovanbl411/gentoo-overlay-standard/blob/638130a268da300cda9cd5ac3abb6e053691b409/audits/baseline.md
