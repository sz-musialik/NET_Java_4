# Laboratorium 4 - Aplikacja webowa w technologii ASP.NET Core
Aplikacja webowa napisana w języku C# wykorzystująca technologię **ASP.NET Core**.

## Aplikacja Webowa
Należało przy pomocy frameworku Razor pozwalającego na osadzenie kodu .NET na stronie internetowej, utworzyć projekt **Blazor Web App** według szablonu. Następnie należało wprowadzić modyfikacje do utworzonego przykładu.

W ramach modyfikacji należało zliczyć liczbę występujących ciepłych dni (temperatura powyżej 15 stopni Celsjusza) i wyświetlić ją na stronie, dodać przycisk, który przy użyciu składni `LINQ` pozwoli odfiltrować tablicę `forecasts` oraz dodać opcję filtrowania po nazwie przy pomocy składni `LINQ` oraz metody `Contains`.

## Model sztucznej inteligencji
Przy pomocy biblioteki **ML.NET** należało wytrenować model, który będzie wykorzystywany do klasyfikacji nastrojów wpisywanych przez użytkownika.

Do wytrenowania modelu wykorzystano plik pochodzący ze zbiorów **Kaggle**:
https://www.kaggle.com/datasets/abhi8923shriv/sentiment-analysis-dataset

W pliku znajdują się dane takie jak nastrój użytkownika piszącego tweeta, określony na podstawie jego treści oraz zawiera dodatkowe informacje takie jak wiek użytkownika, czas napisania posta czy kraj pochodzenia

Po wytrenowaniu modelu należało utworzyć nową podstronę, która na podstawie input tekstowego od użytkownika będzie wypisywać przewidziany przez model nastrój.

## Uruchomienie projektu
Aby uruchomić projekt należy wykorzystać oprogramownie Visual Studio, które umożliwia uruchomienie aplikacji zieloną strzałką **Start Debugging** przy użyciu protokołu **https**. Zmiany w kodzie można aplikować bez wyłączania programu stosując przycisk **Hot Reload** (symbol czerwonego płomienia).
