# Домашнее задание к занятию 11 «Teamcity» Дедяхин Игорь

## Подготовка к выполнению

1. В Yandex Cloud создайте новый инстанс (4CPU4RAM) на основе образа `jetbrains/teamcity-server`.
2. Дождитесь запуска teamcity, выполните первоначальную настройку.
3. Создайте ещё один инстанс (2CPU4RAM) на основе образа `jetbrains/teamcity-agent`. Пропишите к нему переменную окружения `SERVER_URL: "http://<teamcity_url>:8111"`.
4. Авторизуйте агент.
5. Сделайте fork [репозитория](https://github.com/aragastmatb/example-teamcity).
6. Создайте VM (2CPU4RAM) и запустите [playbook](./infrastructure).


## Подготовка к выполнению


1. ВМ я Yandex Cloud созданы

 ![yandex](screenshots/1.png)

2. Авторизирован агент

![agent](screenshots/2.png)

3. Сделан [форк](https://github.com/igorsprint-code/example-teamcity) репозитория

4. Playbook отработал, nexus установлен

![agent](screenshots/3.png)


## Основная часть

1. Создайте новый проект в teamcity на основе fork.
2. Сделайте autodetect конфигурации.
3. Сохраните необходимые шаги, запустите первую сборку master.
4. Поменяйте условия сборки: если сборка по ветке `master`, то должен происходит `mvn clean deploy`, иначе `mvn clean test`.
5. Для deploy будет необходимо загрузить [settings.xml](./teamcity/settings.xml) в набор конфигураций maven у teamcity, предварительно записав туда креды для подключения к nexus.
6. В pom.xml необходимо поменять ссылки на репозиторий и nexus.
7. Запустите сборку по master, убедитесь, что всё прошло успешно и артефакт появился в nexus.
8. Мигрируйте `build configuration` в репозиторий.
9. Создайте отдельную ветку `feature/add_reply` в репозитории.
10. Напишите новый метод для класса Welcomer: метод должен возвращать произвольную реплику, содержащую слово `hunter`.
11. Дополните тест для нового метода на поиск слова `hunter` в новой реплике.
12. Сделайте push всех изменений в новую ветку репозитория.
13. Убедитесь, что сборка самостоятельно запустилась, тесты прошли успешно.
14. Внесите изменения из произвольной ветки `feature/add_reply` в `master` через `Merge`.
15. Убедитесь, что нет собранного артефакта в сборке по ветке `master`.
16. Настройте конфигурацию так, чтобы она собирала `.jar` в артефакты сборки.
17. Проведите повторную сборку мастера, убедитесь, что сбора прошла успешно и артефакты собраны.
18. Проверьте, что конфигурация в репозитории содержит все настройки конфигурации из teamcity.
19. В ответе пришлите ссылку на репозиторий.


## Решение

1. Создан проект на основе форка. 

![project](screenshots/4.png)

2. Сделан autodetect конфигурации.

![autodetect](screenshots/5.png)

3. Запущена первая сборка

![build](screenshots/6.png)

4. Изменены условия сборки

![build](screenshots/7.png)

5. Загружен ```settings.xml```  для deploy

![settings.xml](screenshots/8.png)

6. В pom.xml указан ip ВМ с установленным Nexus

```
<distributionManagement>
		<repository>
				<id>nexus</id>
				<url>http://51.250.46.135:8081/repository/maven-releases</url>
		</repository>
	</distributionManagement>
```

7. Запущена сборка

![build](screenshots/9.png)

Артефакт появился в Nexus

![build](screenshots/10.png)

8. Build configuration в репозиторий:

![build](screenshots/11.png)

9. Создана отдельная ветка `feature/add_reply` в репозитории.

10. Написан новый метод для класса Welcomer  

```java
public String sayNewSpeech(){
		return "Hunter hunted";
	}
```

11. Дополнен тест

```java
@Test
	public void welcomerSaysNewSpeech(){
		assertThat(welcomer.sayNewSpeech(), containsString("Hunter"));
	}
```

12. Сделан пуш

13. Сборка запустилась, тесты прошли успешно

![test](screenshots/12.png)

14. Внесены изменения из произвольной ветки feature/add_reply в master через Merge

![merge](screenshots/13.png)

15. Нет собранного артефакта в сборке по ветке master

![merge](screenshots/14.png)

16. Настрена конфигурацию так, чтобы она собирала .jar в артефакты сборки.

![merge](screenshots/15.png)

17. Повторная сборка прошла успешно

![push](screenshots/16.png)

Артефакты собраны

![push](screenshots/17.png)

18. Ссылка на [репозиторий](https://github.com/igorsprint-code/example-teamcity.git)







