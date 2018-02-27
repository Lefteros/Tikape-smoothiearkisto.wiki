<!DOCTYPE html SYSTEM "http://www.thymeleaf.org/dtd/xhtml1-strict-thymeleaf-4.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:th="http://www.thymeleaf.org">

    <head>
        <title>Raaka-aineet</title>
        <meta charset="utf-8" />
    </head>

    <body>
        <h1>Raaka-aineet</h1>

        <ul>
            <li th:each="RaakaAine: ${aineet}">
                <span th:text="${RaakaAine.nimi}">Raaka-aine</span>
                <span>| Smoothieiden lkm, joissa raaka-aine esiintyy:</span>
                <span th:text="${RaakaAine.lkm}"></span>
                <span></span>
            </li>
        </ul>
        <br />
        <h2>Lisää uusi raaka-aine</h2>
        <br />
        <form method="POST" action="/aine">
            <span>Raaka-aineen nimi:</span><br />
            <input type="text" name="nimi"/><br/>
            <input type="submit" value="Lisää"/>
        </form>
        <ul>
            <li>
                <a href="../">Takaisin listaukseen</a>
            </li>
        </ul>
    </body>
</html>
