# Frontend Survival Kit – ściąga na start

Praktyczna ściąga dla junior frontend developera.
Możesz wrzucić ten plik do repo na GitHubie jako `README.md` albo jako osobny plik `frontend-cheatsheet.md`.

---

## Spis treści

1. [Tworzenie projektu](#tworzenie-projektu)
2. [Git i GitHub](#git-i-github)
3. [JavaScript – podstawowe metody i składnia](#javascript--podstawowe-metody-i-składnia)
4. [Async / await, fetch i API](#async--await-fetch-i-api)
5. [React – komponenty](#react--komponenty)
6. [React – props, state, eventy](#react--props-state-eventy)
7. [React – podstawowe hooki](#react--podstawowe-hooki)
8. [Renderowanie list i warunków](#renderowanie-list-i-warunków)
9. [Formularze](#formularze)
10. [Styled Components – podstawy](#styled-components--podstawy)
11. [Przykładowa struktura projektu](#przykładowa-struktura-projektu)
12. [jsconfig.json – podstawowa konfiguracja](#jsconfigjson--podstawowa-konfiguracja)
13. [Workflow w pracy – branch, commit, PR](#workflow-w-pracy--branch-commit-pr)
14. [Najczęstsze błędy juniora](#najczęstsze-błędy-juniora)
15. [Mini checklista przed commitem](#mini-checklista-przed-commitem)

---

# Tworzenie projektu

## Vite + React

### Utworzenie projektu

```bash
npm create vite@latest my-app
```

Podczas tworzenia wybierz:
- framework: `React`
- variant: `JavaScript` albo `TypeScript`

### Wejście do folderu i instalacja zależności

```bash
cd my-app
npm install
```

### Uruchomienie projektu

```bash
npm run dev
```

### Build produkcyjny

```bash
npm run build
```

### Podgląd buildu

```bash
npm run preview
```

---

## Create React App

> Uwaga: obecnie częściej używa się Vite, ale warto znać CRA, bo możesz trafić na starszy projekt.

### Utworzenie projektu

```bash
npx create-react-app my-app
```

### Wejście do folderu

```bash
cd my-app
```

### Uruchomienie projektu

```bash
npm start
```

### Build produkcyjny

```bash
npm run build
```

---

# Git i GitHub

## Pierwsza konfiguracja Git

```bash
git config --global user.name "Twoje Imię"
git config --global user.email "twojemail@example.com"
```

## Sprawdzenie statusu

```bash
git status
```

## Inicjalizacja repozytorium

```bash
git init
```

## Połączenie lokalnego projektu z GitHubem

```bash
git remote add origin https://github.com/twoj-login/nazwa-repo.git
```

## Dodawanie plików do commita

```bash
git add .
```

albo pojedynczego pliku:

```bash
git add src/App.jsx
```

## Commit

```bash
git commit -m "add login form"
```

## Push

```bash
git push
```

Przy pierwszym pushu często używa się:

```bash
git push -u origin main
```

---

## Klonowanie repozytorium

```bash
git clone https://github.com/twoj-login/nazwa-repo.git
```

## Pobranie najnowszych zmian

```bash
git pull
```

---

## Branching

### Sprawdzenie branchy

```bash
git branch
```

### Utworzenie nowego brancha i przejście na niego

```bash
git checkout -b feature/login-form
```

### Przełączenie się na istniejący branch

```bash
git checkout main
```

---

## Merge

Najpierw przejdź na branch docelowy, np. `main`:

```bash
git checkout main
```

Pobierz najnowsze zmiany:

```bash
git pull
```

Zmerguj brancha:

```bash
git merge feature/login-form
```

---

## Flow pracy w skrócie

```bash
git checkout main
git pull
git checkout -b feature/task-name
# robisz zmiany
git add .
git commit -m "add task"
git push -u origin feature/task-name
```

Potem tworzysz Pull Request na GitHubie.

---

# JavaScript – podstawowe metody i składnia

## Zmienne

```js
const name = 'Sebastian';
let count = 0;
```

- `const` – gdy nie chcesz zmieniać referencji zmiennej
- `let` – gdy wartość będzie się zmieniać

---

## Funkcja tradycyjna

```js
function add(a, b) {
  return a + b;
}
```

## Arrow function

```js
const add = (a, b) => {
  return a + b;
};
```

Krótki zapis:

```js
const add = (a, b) => a + b;
```

---

## if / else

```js
const age = 20;

if (age >= 18) {
  console.log('Pełnoletni');
} else {
  console.log('Niepełnoletni');
}
```

---

## Ternary operator

```js
const message = age >= 18 ? 'Pełnoletni' : 'Niepełnoletni';
```

---

## map()

Służy do tworzenia nowej tablicy.

```js
const numbers = [1, 2, 3];
const doubled = numbers.map((num) => num * 2);

console.log(doubled); // [2, 4, 6]
```

W React bardzo często:

```jsx
{users.map((user) => (
  <li key={user.id}>{user.name}</li>
))}
```

---

## filter()

Służy do filtrowania elementów.

```js
const numbers = [1, 2, 3, 4, 5];
const evenNumbers = numbers.filter((num) => num % 2 === 0);

console.log(evenNumbers); // [2, 4]
```

---

## forEach()

Służy do wykonania czegoś dla każdego elementu.
Nie zwraca nowej tablicy.

```js
const numbers = [1, 2, 3];

numbers.forEach((num) => {
  console.log(num);
});
```

---

## find()

Zwraca pierwszy pasujący element.

```js
const users = [
  { id: 1, name: 'Anna' },
  { id: 2, name: 'Tomek' },
];

const user = users.find((item) => item.id === 2);
console.log(user); // { id: 2, name: 'Tomek' }
```

---

## some()

Sprawdza, czy chociaż jeden element spełnia warunek.

```js
const numbers = [1, 2, 3];
const hasEven = numbers.some((num) => num % 2 === 0);
```

---

## every()

Sprawdza, czy wszystkie elementy spełniają warunek.

```js
const numbers = [2, 4, 6];
const allEven = numbers.every((num) => num % 2 === 0);
```

---

## reduce()

Przydaje się np. do sumowania.

```js
const numbers = [1, 2, 3, 4];
const sum = numbers.reduce((acc, current) => acc + current, 0);

console.log(sum); // 10
```

---

## spread operator

```js
const user = { name: 'Sebastian', age: 38 };
const updatedUser = { ...user, age: 39 };
```

W React bardzo ważne przy aktualizacji stanu:

```js
setFormData((prev) => ({
  ...prev,
  email: 'test@test.com',
}));
```

---

## destructuring

```js
const user = { name: 'Sebastian', age: 38 };
const { name, age } = user;
```

W propsach:

```jsx
function Card({ title, text }) {
  return (
    <div>
      <h2>{title}</h2>
      <p>{text}</p>
    </div>
  );
}
```

---

# Async / await, fetch i API

## Podstawowy async / await

```js
const getData = async () => {
  const response = await fetch('https://jsonplaceholder.typicode.com/users');
  const data = await response.json();
  console.log(data);
};
```

---

## Async / await z try/catch

```js
const getData = async () => {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/users');

    if (!response.ok) {
      throw new Error('Błąd pobierania danych');
    }

    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error.message);
  }
};
```

---

## Fetch w React + loading + error

```jsx
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users');

        if (!response.ok) {
          throw new Error('Nie udało się pobrać użytkowników');
        }

        const data = await response.json();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchUsers();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

---

# React – komponenty

## Podstawowy komponent

```jsx
function App() {
  return <h1>Hello React</h1>;
}

export default App;
```

---

## Komponent z propsami

```jsx
function Button({ text }) {
  return <button>{text}</button>;
}

export default Button;
```

Użycie:

```jsx
<Button text="Kliknij mnie" />
```

---

## Komponent jako arrow function

```jsx
const Button = ({ text }) => {
  return <button>{text}</button>;
};

export default Button;
```

---

# React – props, state, eventy

## useState

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}
```

---

## Obsługa inputa

```jsx
import { useState } from 'react';

function Search() {
  const [value, setValue] = useState('');

  const handleChange = (e) => {
    setValue(e.target.value);
  };

  return <input value={value} onChange={handleChange} />;
}
```

---

## onClick

```jsx
<button onClick={() => console.log('klik')}>Click</button>
```

---

# React – podstawowe hooki

## useState

Służy do przechowywania stanu komponentu.

```jsx
const [isOpen, setIsOpen] = useState(false);
```

---

## useEffect

Służy do efektów ubocznych, np.:
- fetch danych
- nasłuchiwanie eventów
- timer

### Wykonaj raz po zamontowaniu komponentu

```jsx
useEffect(() => {
  console.log('mounted');
}, []);
```

### Wykonaj, gdy zmieni się konkretna wartość

```jsx
useEffect(() => {
  console.log('value changed');
}, [value]);
```

### Cleanup

```jsx
useEffect(() => {
  const handleResize = () => {
    console.log(window.innerWidth);
  };

  window.addEventListener('resize', handleResize);

  return () => {
    window.removeEventListener('resize', handleResize);
  };
}, []);
```

---

## useRef

Przechowuje referencję do elementu DOM lub wartość, która nie powoduje rerenderu.

```jsx
import { useRef, useEffect } from 'react';

function InputFocus() {
  const inputRef = useRef(null);

  useEffect(() => {
    inputRef.current.focus();
  }, []);

  return <input ref={inputRef} />;
}
```

---

## useMemo i useCallback – krótko

Na start nie musisz ich używać wszędzie.
Używaj dopiero, gdy rozumiesz po co optymalizujesz.

---

# Renderowanie list i warunków

## Renderowanie warunkowe – if

```jsx
if (loading) return <p>Loading...</p>;
if (error) return <p>Error</p>;
```

---

## Renderowanie warunkowe – ternary

```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
```

---

## Renderowanie warunkowe – &&

```jsx
{isOpen && <p>Menu open</p>}
```

---

## Listy

```jsx
{items.map((item) => (
  <li key={item.id}>{item.name}</li>
))}
```

> Pamiętaj o `key`.

---

# Formularze

## Prosty formularz

```jsx
import { useState } from 'react';

function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
  });

  const handleChange = (e) => {
    const { name, value } = e.target;

    setFormData((prev) => ({
      ...prev,
      [name]: value,
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        name="name"
        value={formData.name}
        onChange={handleChange}
      />

      <input
        type="email"
        name="email"
        value={formData.email}
        onChange={handleChange}
      />

      <button type="submit">Send</button>
    </form>
  );
}
```

---

## Prosta walidacja emaila

```js
const validateEmail = (email) => {
  return email.includes('@');
};
```

Lepszy przykład regex:

```js
const validateEmail = (email) => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
};
```

---

# Styled Components – podstawy

## Instalacja

```bash
npm install styled-components
```

---

## Podstawowy przykład

```jsx
import styled from 'styled-components';

const Wrapper = styled.div`
  padding: 20px;
  background-color: #111;
`;

const Title = styled.h1`
  color: white;
  font-size: 32px;
`;

function App() {
  return (
    <Wrapper>
      <Title>Hello</Title>
    </Wrapper>
  );
}

export default App;
```

---

## Style zależne od propsów

```jsx
import styled from 'styled-components';

const Button = styled.button`
  background-color: ${({ primary }) => (primary ? 'royalblue' : 'gray')};
  color: white;
  border: none;
  padding: 12px 20px;
  cursor: pointer;
`;

function App() {
  return <Button primary>Zapisz</Button>;
}
```

---

## Media queries

```jsx
const Box = styled.div`
  width: 100%;

  @media (min-width: 768px) {
    width: 50%;
  }
`;
```

---

# Przykładowa struktura projektu

```bash
src/
  components/
    Button/
      Button.jsx
      Button.styles.js
  pages/
    Home.jsx
  hooks/
    useFetch.js
  utils/
    helpers.js
  services/
    api.js
  styles/
    theme.js
  App.jsx
  main.jsx
```

---

# jsconfig.json – podstawowa konfiguracja

Dzięki temu możesz robić importy aliasami, np.:

```js
import Button from 'components/Button/Button';
```

zamiast:

```js
import Button from '../../../components/Button/Button';
```

## Przykład `jsconfig.json`

```json
{
  "compilerOptions": {
    "baseUrl": "src"
  },
  "include": ["src"]
}
```

---

# Workflow w pracy – branch, commit, PR

## Typowy flow

### 1. Przejdź na główny branch

```bash
git checkout main
```

### 2. Pobierz najnowsze zmiany

```bash
git pull
```

### 3. Stwórz nowy branch

```bash
git checkout -b feature/add-contact-validation
```

### 4. Zrób task

### 5. Dodaj zmiany

```bash
git add .
```

### 6. Commit

```bash
git commit -m "add contact form validation"
```

### 7. Push

```bash
git push -u origin feature/add-contact-validation
```

### 8. Utwórz Pull Request

Na GitHubie / GitLabie tworzysz PR i prosisz o review.

---

# Najczęstsze błędy juniora

## Git

- commit bez sprawdzenia zmian
- praca bez aktualizacji `main`
- wrzucanie przypadkowych plików

## React

- brak `key` przy `map()`
- modyfikowanie stanu bez kopiowania obiektu/tablicy
- zbyt duży komponent robiący wszystko
- zły dependency array w `useEffect`

## JavaScript

- mylenie `map()` z `forEach()`
- brak `return` w callbacku
- brak obsługi błędów przy fetch

## CSS / Styled Components

- zbyt dużo stylu w jednym pliku
- brak responsywności
- brak spójnych nazw

---

# Mini checklista przed commitem

Przed każdym commitem sprawdź:

- [ ] Czy projekt się uruchamia?
- [ ] Czy nie ma błędów w konsoli?
- [ ] Czy kod działa tak, jak powinien?
- [ ] Czy usunąłem zbędne `console.log()`?
- [ ] Czy commit message ma sens?
- [ ] Czy nie wrzucam niepotrzebnych plików?

---

# Szybkie przypomnienie – CSS center

## Flexbox center

```css
display: flex;
justify-content: center;
align-items: center;
```

## Grid center

```css
display: grid;
place-items: center;
```

---

# Szybkie przypomnienie – najczęstsze rzeczy w React

## Import hooków

```jsx
import { useEffect, useState, useRef } from 'react';
```

## useState

```jsx
const [isOpen, setIsOpen] = useState(false);
```

## useEffect raz po mount

```jsx
useEffect(() => {
  // code
}, []);
```

## onClick

```jsx
<button onClick={handleClick}>Click</button>
```

## onChange

```jsx
<input value={value} onChange={(e) => setValue(e.target.value)} />
```

---

# Szybkie przypomnienie – kiedy użyć której metody

## `map()`
Gdy chcesz przekształcić tablicę i dostać nową tablicę.

## `filter()`
Gdy chcesz odfiltrować część elementów.

## `forEach()`
Gdy chcesz coś wykonać dla każdego elementu, ale nie potrzebujesz nowej tablicy.

## `find()`
Gdy chcesz znaleźć jeden konkretny element.

## `reduce()`
Gdy chcesz zredukować tablicę do jednej wartości, np. sumy.

---

# Dobra praktyka na start pracy

Kiedy czegoś nie wiesz:

1. Spróbuj sam.
2. Sprawdź dokumentację / internet / swoją ściągę.
3. Jeśli nadal nie działa – zapytaj.
4. Pokazuj, co już próbowałeś.

Przykład:

> Próbowałem podejścia A i B, ale nadal nie działa. Wydaje mi się, że problem może być w `useEffect`. Czy możesz rzucić okiem?

To jest bardzo dobre zachowanie juniora.

---

# Na koniec

Nie musisz wszystkiego pamiętać z głowy.
W pracy liczy się:
- umiejętność dochodzenia do rozwiązania,
- zadawanie pytań,
- robienie progresu,
- spokojne rozbijanie problemu na mniejsze części.

