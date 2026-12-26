#  Projects related to DOM

## project 1 - Background Color Chnager
```javascript
// selecting buttons 
const button = document.querySelectorAll('.button')
// selecting body
const body = document.querySelector('body')

button.forEach( function(btn){
    console.log(btn)
    btn.addEventListener('click', function(event){
        // console.log(event)
        // console.log(event.target)
        
        if(event.target.id === 'grey' || 'white' || 'green' || 'yellow'){
            body.style.backgroundColor = event.target.id
        }
        // if(event.target.id === 'white'){
        //     body.style.backgroundColor = event.target.id
        // }
        // if(event.target.id === 'green'){
        //     body.style.backgroundColor = event.target.id
        // }
        // if(event.target.id === 'yellow'){
        //     body.style.backgroundColor = event.target.id
        // }
    })
});

```

## Project 2 - BMI Calculator

```javascript
const form = document.querySelector('form')

form.addEventListener('submit', function(e){
    e.preventDefault()

    const height = parseInt(document.querySelector('#height').value)
    const weight = parseInt(document.querySelector('#weight').value)
    const results = document.querySelector('#results')

    if(height === '' || height<0 || isNaN(height)){
        results.innerHTML = `Please Give a valid height ${height}`

    }else if(weight === '' || weight<0 || isNaN(weight)){
        results.innerHTML = `please Give a valid weight ${weight}`
    }else{
        const bmi = (weight / ((height * height) / 10000)).toFixed(2);
        // show result 
        results.innerHTML = `<span>${bmi}</span>`
    }

})

```

## Project 3 - live clock

```javascript

const clock = document.getElementById('clock')



setInterval(function(){
    let date = new Date()
    // console.log(date.toLocaleTimeString());
    clock.innerHTML = date.toLocaleTimeString();

}, 1000)

```

## Project 4 - Guess the Number Game

```javascript

let randomNumber = parseInt(Math.random() * 100 + 1);

const submit = document.querySelector('#subt')
const userInput = document.querySelector('#guessField')
const guessSlot = document.querySelector('.guesses')
const remaining = document.querySelector('.lastResult')
const lowOrHi = document.querySelector('.lowOrHi')
const startOver = document.querySelector('.resultParas')

const p = document.createElement('p')

let prevGuess = []
let numGuess = 1

let playGame = true

if(playGame){
    submit.addEventListener('click', function(e){
        e.preventDefault()
        const guess = parseInt(userInput.value)
        // console.log(guess)
        validateGuess(guess)

    })
}

function validateGuess(guess){
    if(isNaN(guess)){
        alert("Please enter a valid Number")
    }else if(guess < 1){
        alert("Please enter a number more than 1")
    }else if(guess > 100){
        alert("Please enter a number less than 100")
    }else{
        prevGuess.push(guess)
        if(numGuess === 11){
            displayGuess(guess)
            displayMessage(`Game Over. Random number was ${randomNumber}`)
            endGame()
        }else{
            displayGuess(guess)
            checkGuess(guess)
        }
    }
}

function  checkGuess(guess){
    if(guess === randomNumber){
        displayMessage("You guessed it right")
        endGame()
    }else if(guess < randomNumber){
        displayMessage("Number is TOO Low !")
    }else if(guess > randomNumber){
        displayMessage("Number is TOO High !")
    }
}

function displayGuess(guess){
    userInput.value = ''
    guessSlot.innerHTML += `${guess}, `
    numGuess++
    remaining.innerHTML = `${11 - numGuess}`
}

function displayMessage(message){
    lowOrHi.innerHTML = `<h2>${message}</h2>`
}

function endGame(){
    userInput.value = ''
    userInput.setAttribute('disabled', '')
    p.classList.add('button')
    p.innerHTML = `<h2 id="newGame">Start new Game</h2>`
    startOver.appendChild(p)
    playGame = false
    newGame()
}

function newGame(){
    const newGameButton = document.querySelector('#newGame')
    newGameButton.addEventListener('click', function(e){
        
        randomNumber = parseInt(Math.random() * 100 + 1);
        prevGuess = []
        numGuess = 1
        guessSlot.innerHTML = ''
        remaining.innerHTML = `${11 - numGuess}`
        userInput.removeAttribute('disabled')
        startOver.removeChild(p)

        playGame = true

    })
}

```