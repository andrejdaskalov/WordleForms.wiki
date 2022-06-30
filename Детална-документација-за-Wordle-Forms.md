## Околина
Wordle Forms е изработена во Windows Forms за .NET Framework 4.7.2.  
Изградена е во `.exe` фајл за _Windows_.

## Архитектура 
Играта е изградена по класичен објектно-ориентиран пристап и користење на **iterator pattern**.  
UI логиката се чува во самите форми, додека бизнис логиката на играта се чува во `Board` класата.  
`Board` работи со податочна/помошна класа `LetterBox`.   
### `LetterBox` 
ги чува сите статички променливи и константи кои му се потребни како фонтови, бои, `Pen`s.  Исто така ги содржи и главните атрибути: 
```cs
//public fields
public string Letter { get; set; }
public bool IsSelected { get; set; }
public LetterBoxState State { get; set; }
```
Самиот LetterBoxState е `enum` кој ја моделира состојбата на соодветниот Letterbox. Ги содржи состојбите:
```cs
 // An enumerator denoting the state of the letter box. 
    public enum LetterBoxState
    {
        Positioned, //  correctly guessed and at the correct spot, green
        Guessed,    //  correctly guessed but NOT in the correct spot, yellow
        Incorrect,  // letter should not be in word, grayed out
        Default     // letterbox has not been used yet

    }
```
|Пример|Состојба|
|---|---|
| ![positioned](https://user-images.githubusercontent.com/41647331/176425997-8aa366eb-b69f-4166-be59-24f14433e5ee.png) | `Positioned` |
| ![image](https://user-images.githubusercontent.com/41647331/176426955-617ff7da-5a4f-40f9-a668-28c1c8636288.png) | `Guessed` |
| ![image](https://user-images.githubusercontent.com/41647331/176427084-8c3afecc-cb10-44e0-b61c-1e9c0f7dfeb6.png) | `Incorrect` |
| ![image](https://user-images.githubusercontent.com/41647331/176427146-8782adf6-a126-4b19-aa62-5d07449b1a91.png) | `Default` |

`Draw(Graphics g)` методот во LetterBox автоматски ја исцртува соодветната боја врз основа на состојбата на LetterBoxState.

### `Board`
класата ги содржи сите соодветни методи и податочни структури за играта.  
За лесно исцртување на самиот простор за играње, Board содржи матрица од LetterBox. `public LetterBox[][] LetterGrid;`. Ја користи матрицата за пресметување на позицијата за исцртување на секое LetterBox.
Истите `LetterBox`s се исто така организирани и во структури од вгнездени двојно-пповрзани листи, за лесна итерација низ самите LetterBox без потреба за одржување бројачи.   
`public LinkedListNode<LetterBox> CurrentLetter;` ја преставува моментално селектираната буква. Се чува замотана во `LinkedListNode` бидејќи ова ни ги задржува релациите на поврзана листа и можеме лесно да повикаме `Next()` за да се придвижиме на следната буква.   
`public LinkedListNode<LinkedList<LetterBox>> CurrentWord;` го преставува зборот (редицата) која е моментално во фокус. Замотана е во `LinkedListNode` за да може лесно да се движиме на следен збор.  
`public LinkedList<LinkedList<LetterBox>> WordsOnTable;` е листа од сите зборови(а тие самите се листа од букви), и ја преставува целата табла на играње во форма на ***поврзани вгнезгени листи***.

Повеќе информации за оваа класа има во нејзината [страница во документацијата](https://github.com/andrejdaskalov/WordleForms/wiki/Board-%D0%BA%D0%BB%D0%B0%D1%81%D0%B0).  

### VirtualKeyboard
оваа класа содржи објекти од тип `Key` (класи дефинирани во овој проект), и тие имаат единствена функција да ја прикажуваат тастатурата.  Слични на LetterBox.

### UserScore
Класата содржи информации за број на победи, вкупно завршени игри и распределба на бројот на обиди до победа.  
```cs
public int GamesPlayed { get; set; }
public int Wins { get; set; }
public Dictionary<int,int> NumberOfGuesses { get; set; }
```
класата е серијализибилна и се сместува во бинарен формат во фолдерот `Documents` кај секој корисник.


### Класен дијаграм
![wordleformsclasses drawio(3)](https://user-images.githubusercontent.com/41647331/176703345-89c92ab6-283f-4e39-8d09-32b6e2aee11b.png)


