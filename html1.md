<!DOCTYPE html>

<html>
    <head>
        <title>Smoothie</title>
        <meta charset="UTF-8" />
    </head>

    <body>
        <h1 th:text="${Smoothie.nimi}">Smoothie</h1>

        <ul>
            <li th:each="RaakaAine: ${RaakaAineet}">
                <span th:text="${RaakaAine.nimi}">Raaka-aine</span>
                <span>| </span>
                <span th:text="${RaakaAine.maara}">asd</span> 
                <span>| </span>
                <span th:text="${RaakaAine.ohje}">asd</span> 
                <span>| Järjestys: </span>
                <span th:text="${RaakaAine.jarjestys}">asd</span>
            </li>
        </ul>

        <ul>
            <li>
                <a href="../../">Takaisin listaukseen</a>
            </li>

        </ul>

    </body>

</html>
