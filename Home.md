Welcome to the Ross wiki!
[https://codehs.com/editor/sandbox](https://codehs.com/editor/sandbox)
`//Function start holds the moves needed to make my own Final Project Program
function start(){
    dizzyRandom();
    lotsOfColors();
    turnRight();
    colorCrazy();
    turnRight();
    move();
    dizzyRandom();
    turnRight();
    move();
    dizzyRandom();
    lotsOfColors();
    turnAround();
    colorCrazy();
    turnLeft();
}
//Function dizzyRandom make Karel dizzy and spill random colors, but there's a possibility there would be no color
function dizzyRandom(){
    turnLeft();
    turnLeft();
    turnLeft();
    turnLeft();
    if(randomChance(0.5)){
        paint(Color.random());
    }
}
//Function jumpCrazy has Karel jump from one coordinate to the one above but moved on space forward
function jumpCrazy(){
    turnLeft();
    move();
    dizzyRandom();
    turnRight();
    move();
    dizzyRandom();
}
//This colorCrazy function has Karel move in a vertical line but gets dizzy on the way, spewing colors everywhere
function colorCrazy(){
    while(frontIsClear()){
        move();
        if(randomChance(0.5)){
            paint(Color.random())
        }
    }
}
//This lotsOfColors function simply repeats jumpCrazy, spewing random colors on the grid while jumping
function lotsOfColors(){
    while(frontIsClear()){
        jumpCrazy();
    }
}`