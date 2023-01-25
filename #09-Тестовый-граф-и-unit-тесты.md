## Тестовый граф
<img width="400" alt="image" src="https://user-images.githubusercontent.com/96514857/214570898-7c92eef2-262a-4dd5-9ba2-f8cccff1ba21.png">

Тестовые пути:

* t1 1,2,7;
* t2 1,2,3,7;
* t3 1,2,4,7;
* t4 1,2,5,7;
* t5 1,2,6,7;

1. запуск приложения;
2. открытие главного окна;
3. добавление книги;
4. удаление книги;
5. редактирование книги;
6. поиск книг;
7. закрытие приложения.


Тестовый путь 1: запуск приложения, открытие главного окна, завершение работы приложения.

Тестовый путь 2: запуск приложения, открытие главного окна, добавление книги, завершение работы приложения.

Тестовый путь 3: запуск приложения, открытие главного окна, удаление книги, завершение работы приложения.

Тестовый путь 4: запуск приложения, открытие главного окна, редактирование книги, завершение работы приложения.

Тестовый путь 5: запуск приложения, открытие главного окна, поиск книг, завершение работы приложения.

## Unit test
package com.example.bookregister2;


import javafx.application.Platform;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;


public class BookTest {

    @BeforeAll
    static void initJfxRuntime() {
        Platform.startup(() -> {});
    }


    @Test
    public void getBookName() {
        Book book = new Book("1984","Джордж Оруэлл","Роман","Есть");
        assertEquals("1984", book.getBookName());
    }
    @Test
    public void getBookAuthor() {
        Book book = new Book("1984","Джордж Оруэлл","Роман","Есть");
        assertEquals("Джордж Оруэлл", book.getBookAuthor());
    }
    @Test
    public void getBookGenre() {
        Book book = new Book("1984","Джордж Оруэлл","Роман","Есть");
        assertEquals("Роман", book.getBookGenre());
    }
    @Test
    public void getBookPresence() {
        Book book = new Book("1984","Джордж Оруэлл","Роман","Есть");
        assertEquals("Есть", book.getBookPresence());
    }}

![209709585-d1ea7fe6-c8fb-4534-9909-eaf97572705f](https://user-images.githubusercontent.com/96514857/214571363-3acad52b-f3c3-4bd3-9e0f-549ca07c6593.png)
