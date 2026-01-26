# Практическая работа 2 – Многофайловые проекты
ФИО: Иванова Елизавета Алексеевна 

Курс: 1

Группа: 1об_ПОО/25

## Цель работы:
Научиться организовывать проекты на языке C, разбивая их на несколько исходных файлов и используя GNU Make для автоматизации сборки. Задания должны помочь будущим учителям информатики: 
- Освоить принципы модульного программирования.
- Научиться составлять Makefile для сборки многофайловых проектов.
- Разработать оригинальные учебные примеры, которые можно адаптировать для школьников.

## Задачи:
1. Система управления студентами. Создать многофайловый проект, реализующий простейшую систему управления записями студентов. Проект должен включать модули для работы со структурой «Студент», функций добавления и вывода данных, а также Makefile для сборки проекта.
2. Игра «Угадай число». Разработать многофайловый проект, реализующий консольную игру «Угадай число». Программа должна генерировать случайное число, принимать ввод пользователя и сообщать, является ли введённое значение слишком высоким или слишком низким. Для автоматизации сборки проекта напишите Makefile.

## Математическая модель
1. Студент = {Имя: string, Возраст: int, Средний_балл: float}
Массив_студентов = [Студент₁, Студент₂, ..., Студентₙ]
Функции:
    addStudent(Студент, Имя, Возраст, Балл) → void
    printStudent(Студент) → void
2. Пусть:
    lower = 1 (нижняя граница)
    upper = 100 (верхняя граница)
    target ∈ [lower, upper] (случайное число)
    guess ∈ ℤ (догадка пользователя)
    Функции:
    generateNumber(lower, upper) → target
    checkGuess(target, guess) → 
        ⎧ -1, если guess < target
        ⎨  0, если guess = target
        ⎩  1, если guess > target

## **Список идентификаторов**

### **Задача 1: Система управления студентами**

| Имя переменной/функции | Тип данных | Смысловое обозначение |
|------------------------|------------|-----------------------|
| `Student` | `struct` | Структура для хранения данных студента |
| `name` | `char[50]` | Имя студента |
| `age` | `int` | Возраст студента |
| `grade` | `float` | Средний балл студента |
| `students` | `Student[3]` | Массив студентов |
| `addStudent()` | `void` | Функция добавления данных студента |
| `printStudent()` | `void` | Функция вывода информации о студенте |

### **Задача 2: Игра «Угадай число»**

| Имя переменной/функции | Тип данных | Смысловое обозначение |
|------------------------|------------|-----------------------|
| `lower` | `int` | Нижняя граница диапазона |
| `upper` | `int` | Верхняя граница диапазона |
| `target` | `int` | Загаданное число |
| `guess` | `int` | Догадка пользователя |
| `result` | `int` | Результат проверки догадки |
| `generateNumber()` | `int` | Генерация случайного числа |
| `checkGuess()` | `int` | Проверка догадки |

---

## **Код программы**

### **Задача 1: Система управления студентами**

**Файл: `student.h`**
```c
#ifndef STUDENT_H
#define STUDENT_H

#include <stdio.h>
#include <string.h>

struct Student {
    char name[50];   
    int age;       
    float grade;     
};

void addStudent(struct Student *s, const char *name, int age, float grade);

void printStudent(const struct Student *s);

#endif
```

**Файл: `student.c`**
```c
#include "student.h"

void addStudent(struct Student *s, const char *name, int age, float grade) {
    strcpy(s->name, name);  
    s->age = age;           
    s->grade = grade;     
}

void printStudent(const struct Student *s) {
    printf("Имя: %s\n", s->name);
    printf("Возраст: %d\n", s->age);
    printf("Средний балл: %.2f\n", s->grade);
}
```

**Файл: `main.c`**
```c
#include "student.h"

int main(void) {
    struct Student students[3];
    
    addStudent(&students[0], "Иванов", 20, 4.7);
    addStudent(&students[1], "Петров", 21, 4.3);
    addStudent(&students[2], "Сидоров", 19, 4.9);
    
    for (int i = 0; i < 3; i++) {
        printf("Студент %d:\n", i + 1);
        printStudent(&students[i]);
        printf("\n");
    }
    
    return 0;
}
```

**Файл: `Makefile`**
```makefile
CC = gcc
CFLAGS = -Wall -O2
SRC = main.c student.c
OBJ = $(SRC:.c=.o)
TARGET = student_manager

all: $(TARGET)

$(TARGET): $(OBJ)
	$(CC) -o $@ $^ $(CFLAGS)

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(OBJ) $(TARGET)

.PHONY: all clean
```

### **Задача 2: Игра «Угадай число»**

**Файл: `game.h`**
```c
#ifndef GAME_H
#define GAME_H

int generateNumber(int lower, int upper);

int checkGuess(int target, int guess);

#endif
```

**Файл: `game.c`**
```c
#include <stdlib.h>
#include "game.h"

int generateNumber(int lower, int upper) {
    return lower + rand() % (upper - lower + 1);
}

int checkGuess(int target, int guess) {
    if (guess == target) {
        return 0;        
    } else if (guess < target) {
        return -1;      
    } else {
        return 1;        
    }
}
```

**Файл: `main.c`**
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include "game.h"

int main(void) {
    int lower = 1, upper = 100;
    int target, guess, result;
    
    srand(time(NULL));
    
    target = generateNumber(lower, upper);
    
    printf("Угадайте число от %d до %d:\n", lower, upper);
    
    do {
        printf("Введите вашу догадку: ");
        scanf("%d", &guess);
        
        result = checkGuess(target, guess);
        
        if (result == -1) {
            printf("Слишком мало!\n");
        } else if (result == 1) {
            printf("Слишком много!\n");
        }
    } while (result != 0);
    
    printf("Поздравляем! Вы угадали число %d.\n", target);
    
    return 0;
}
```

**Файл: `Makefile`**
```makefile
CC = gcc
CFLAGS = -Wall -O2
SRC = main.c game.c
OBJ = $(SRC:.c=.o)
TARGET = guess_game

all: $(TARGET)

$(TARGET): $(OBJ)
	$(CC) -o $@ $^ $(CFLAGS)

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(OBJ) $(TARGET)

.PHONY: all clean
```

## Результаты выполненной работы
Задача 1:
![Выполнение программы](https://raw.githubusercontent.com/elizabethivanova2412/Pract_rabota_2_Ivanova_Elizaveta/main/задача-1.png)
Задача 2:
![Выполнение программы](https://raw.githubusercontent.com/elizabethivanova2412/Pract_rabota_2_Ivanova_Elizaveta/main/задача-2.png)
