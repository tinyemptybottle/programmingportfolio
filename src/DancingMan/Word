// Emily Yang
// download word_bank.txt for code to run

class Word {
  // member variables
  String[] wlist;
  int listLength;
  int randomIndex;
  String randomWord;
  String allGuesses;
  String wrongGuesses;
  char guess;
  boolean showLetter;
  boolean won;

  //constructor
  Word() {
    wlist = loadStrings("word_bank.txt");
    listLength = wlist.length;
    randomIndex = (int) random(0, listLength);
    randomWord = wlist[randomIndex].toUpperCase();
    allGuesses = "";
    wrongGuesses = "";
    guess = ' ';
    showLetter = false;
    //print(randomWord);
  }
  //methods

  void showLetter(String guess) {
    guess = guess.toUpperCase();
    if (randomWord.contains(guess)) {
      showLetter = true;
      allGuesses += guess;
    } else {
      wrongGuesses += guess;
    }
  }

  void keyPressed() {
    String pressed = str(key).toUpperCase();
    if (!allGuesses.contains(pressed)) {
      allGuesses += pressed;
      if (!randomWord.contains(pressed)) {
        wrongGuesses += pressed;
      }
    }
    showLetter = true;
  }

  void display() {
    stroke(255);
    strokeWeight(3);
    fill(255);
    textSize(30);
    for (int i = 0; i < randomWord.length(); i++) {
      int startX = (250) + (50*i);
      line(startX, 70, startX + 30, 70);

      if (showLetter == true) {
        if (allGuesses.contains(str(randomWord.charAt(i)))) {
          text(randomWord.charAt(i), startX + 15, 50);
        }
      }
    }
    textSize(20);
    text("Wrong guesses: " + wrongGuesses.length(), 800, 50);
  }


  boolean won() {
    for (int i = 0; i < randomWord.length(); i++) {
      String letter = str(randomWord.charAt(i));
      if (!allGuesses.contains(letter)) {
        return false;
      }
    }
    return true;
  }
}
