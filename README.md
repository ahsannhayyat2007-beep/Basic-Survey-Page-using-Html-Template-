<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Forms</title>
</head>
<body>
    <form action="/action.php">
    <input type="text" placeholder="username">
    <br>
    <input type="password" placeholder="Password">
    <h5>Select your class:</h5>
    <label for="101">
    <input type="radio" value="class xi" name="class" id="101">class XI
    </label>
    <br>
    <label for="102">
    <input type="radio" value="class xii" name="class" id="102">class XII
    </label>
    <br>
    <h5>Select Fav Subjects</h5>
   <label for="math">
    <input type="checkbox" value="math" name="subject" id="103">Math
     </label> 
    <br><br>
    <label for="chem">
    <input type="checkbox" value="chemistry" name="subject" id="104">Chemistry
     </label> 
    <br><br>
    <label for="phy">
    <input type="checkbox" value="physics" name="subject" id="105">Physics
     </label> 
    <br><br>
    <label for="Cs">
    <input type="checkbox" value="computer science" name="subject" id="106">Computer Science
    </label>
    <br><br>
    <select name="city">
        <option value="rawalpindi">Rawalpindi</option>
        <option value="islamabad">Islamabad</option>
        <option value="lahore">Lahore</option>
        <option value="Karachi">Karachi</option>
    </select>
    <br><br>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/HcOc7P5BMi4?si=Nver1tiItv15VHol" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    <br><br>
    <iframe src="https://share.google/SpuyREJAvljEsdCbk" width="560" height="315"></iframe>
    <br><br>
     <textarea name="feedback" id="101" placeholder="please give your valuable feedback here" rows=5></textarea>
    <br><br>
    <input type="submit" value="submit">
    <br><br>
     </form>
</body>
</html>
