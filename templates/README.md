# Шаблоны для оверлея

Заготовки сопровождают [проект стандарта v0.4](../STANDARD.md); до его
утверждения действует [v0.3](https://github.com/vovanbl411/gentoo-overlay-standard/blob/ae8680a9a0c5a32a6e50a46ea6324d96c3993e98/STANDARD.md).
Выберите полезные примеры и замените заполнители `⟨…⟩` сведениями о своём оверлее.
Описания можно добавить в существующие документы.

- [README](overlay/README.md) и [английская версия](overlay/README.en.md)
  показывают, как описать подключение, установку и обновление пакетов.
- [AGENTS.md](overlay/AGENTS.md) показывает, как дать агенту рабочие
  правила и ссылки на источники истины.
- [Автоматизация](overlay/docs/AUTOMATION.md) ([EN](overlay/docs/AUTOMATION.en.md)) и
  [проверки и восстановление](overlay/docs/CI_AND_SECURITY.md) ([EN](overlay/docs/CI_AND_SECURITY.en.md)) помогают
  объяснить путь обновления и диагностику.
- [CI](overlay/.github/workflows/ci.yml), [Dependabot](overlay/.github/dependabot.yml)
  и [.gitignore](overlay/.gitignore) — примеры конфигурации инструментов.
- [Чек-лист внедрения](adoption-checklist.md) помогает собрать результаты
  проверки конкретной ревизии оверлея.

## Как адаптировать пример CI

Workflow запускает Python unit-тесты на PR в `main` и при изменениях
`main`. Подставьте свою целевую ветку и каталог тестов. Из корня
оверлея с Python 3 можно повторить запуск той же командой:

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -p 'test_*.py' -v
```

`-s` задаёт каталог, `-p` отбирает файлы по имени, `-v` показывает отдельные
тесты. Переменная окружения отключает запись `.pyc`. Проверьте, что команда
нашла и выполнила ожидаемые тесты. [Эксперимент с каталогами тестов](../audits/test-layout.md)
