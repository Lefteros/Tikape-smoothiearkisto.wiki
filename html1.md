<!DOCTYPE html SYSTEM "http://www.thymeleaf.org/dtd/xhtml1-strict-thymeleaf-4.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:th="http://www.thymeleaf.org">

    <head>
        <title>Smoothielista</title>
        <meta charset="utf-8" />
    </head>

    <body>
        <h1>Smoothielista</h1>
        
        <ul>
            <li th:each="annos : ${annos}">
                <a th:href="@{~/smoothie/{id} (id=${annos.id})}"> 
                    <span th:text="${annos.nimi}">Smoothie</span>
                </a>
                
            </li>
           
        </ul>
        <br />
        <ul>
            <li><a href="/smoothie">Luo uusi Smoothie</a></li>
            <li><a href="/aine">Tarkastele ja lisaa raaka-aineta</a></li>
        </ul>
    </body>
</html>
