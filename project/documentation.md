# Project Documentation

<img height="200" src="https://github.com/user-attachments/assets/2b14709b-ce2f-4bbb-b2ff-6075e6591373" />  

<br/>
<br/>

This markdown file contains the entire process I went through to create the piano. Labelled images are used throughout this document.  

## Initial Plan

Sometimes for creative projects, I have a strong vision for the finished product, and rarely change things during development. This is the case with this project, where I knew exactly what I wanted to make, and how to go about making it. During the first class where we discussed potential ideas for our final projects, I wrote:  

> my urrent ide: an ultrasonic sensor that detects key movement on a 'wireless piano' with a sound output and many notes. the entire thing would be hot glued with cardboard along with the weighted keys.  

Apart from the weighted keys, this is very close to what I made. Since I was leaving in December, and had to have my project finished by then (since I had to return the Arduino kit), I knew I had to go for something a bit simpler than usual.  

<img height="300" alt="Final concept artwork" src="https://github.com/user-attachments/assets/ced55a2f-72c8-4770-bf3d-1954f02c1a81" />

`Fig 1: Final concept artwork`

Pictured above is the first visualization of the piano, where the ultrasonic sensor is visible, positioned just above the keys, so what when A key is pressed, the change in distance is detected.  

## Development Process

After verifying that the ultrasonic sensor measured accurately (using code from `learning_log.md`), I could get to work.

<img height="350" alt="Cutting the boards" src="https://github.com/user-attachments/assets/b7f43f8a-3b26-4c9c-b5ab-a00fcf0cff66" />

`Fig 2: Cutting the boards`

Before starting, I bought some craft card, which I am very glad I did, as using cardboard would have been a pain. With the card I measured and cut the card to build the shell of the piano. I did not make measurement plans, but rather cut whichever piece I needed in the size measured. I did however cut in increments of 5 centimeters (the entire piano is 30cm x 15cm x 15cm).

<img height="350" alt="A collection of parts" src="https://github.com/user-attachments/assets/2f78a91e-8ce7-4ead-98f0-fea5eb58bfdf" />

`Fig 3: A collection of parts`

I did not want to start hot glueing the parts together until I had enough parts for the piano to stand on its own without risking any damage. I used thicker card for the shell, and saved the thinner card (which is easier to cut) for the keys.

<img height="350" alt="Beginning to hot glue" src="https://github.com/user-attachments/assets/a647410e-1128-4a5e-9573-35b09f49fc7f" />

`Fig 4: Beginning to hot glue`

To make sure the shell didn't collapse while hot glueing, I had a friend hold the boards in place while the glue dried. This went smoothly.

<img height="350" alt="The frame standing" src="https://github.com/user-attachments/assets/7244929d-d45f-4fe4-94ec-4f6640b1c679" />

`Fig 5: The frame standing`

Figure 4 shows the frame of the piano finished, however the internal the panels are not hot glued, since then the keys would not fit properly, and any changes would be near impossible without ripping the panels off, which I strongly wanted to avoid. Now the question was how to design the keys in a shape that successfully hit the ultrasonic sensor while still feeling like piano keys and fitting inside the box.

<img height="350" alt="Designing the keys" src="https://github.com/user-attachments/assets/b5aa980c-722b-423b-b8cf-8083b5a4dd93" />
<img height="350" alt="Designing the keys" src="https://github.com/user-attachments/assets/83716bd8-69b8-467c-82ab-2936a30af556" />

`Fig 6, 7: Designing the keys`

Drafting the shape of the keys was difficult. This was something I should have probably measured out before beginning to craft. The concept in Figure 1 was made mainly to showcase the functionality of the piano, and not as a 1:1 recreation. It became clear when designing that the keys in the initial sketch would not suffice. With a little planning, the clear winner was the middle design in Figure 7, alongside adding spokes for the keys to rest on.

<img height="350" alt="Construction of keys" src="https://github.com/user-attachments/assets/e367c7a8-3c43-47de-a3ad-fd0dca318fea" />
<img height="350" alt="Construction of keys" src="https://github.com/user-attachments/assets/498b85c2-a55d-45de-9c56-6fe6747908bc" />

`Fig 8, 9: Construction of keys`

The shape of the keys were convenient to cut, since a rectangle could turn into two keys. To try to improve balance on the final design, I decided to cut four separate key 'panels' and glue them together to form one key (seen in Figure 9), instead of using a separate piece for the surface of the key (as seen in Figure 1). I decided to make 8 keys, which allows for a full octatonic scale to be played.

<img height="350" alt="Key showcase" src="https://github.com/user-attachments/assets/1e33f525-9840-4bb5-a428-31183b14a3c5" />

`Fig 10: Key showcase`

Figure 10 shows the keys in the piano on the spokes made of wooden cooking skewers. The two spokes on either side prevent the key from being pressed too far down and allow the keys to return to a flat resting position. The panel where the ultrasonic sensor should sit is only for testing, the placements of the skewers, and then transferred onto the real panel once everything fits right.

<img height="350" alt="Potential railing for the keys" src="https://github.com/user-attachments/assets/0ad1e198-2525-442a-b756-ad5f0d2bc65f" />
<img height="350" alt="Potential railing for the keys" src="https://github.com/user-attachments/assets/6169957a-f2b2-46ce-baba-07f454fa863f" />

`Fig 11, 12: Potential railing for the keys`

One of the biggest challenges was deciding how to hold the keys in place. Figure 11 was one idea, using cardboard to fill the space inbetween the keys, but this caused too many friction points and room for problems. Since I had many skewers remaining, I settled on the design in Figure 12, where each key is held in place with two diagonal skewers.

<img height="350" alt="Piano with keys in place" src="https://github.com/user-attachments/assets/5d805bdd-d434-4cff-8962-e2f51c4326a3" />

`Fig 13: Piano with keys in place`

Here the keys are now fully glued in place along with the railings made from skewers. The two gaps at the top of the piano come from errors with measuring, and were later filled in with two cut skewers and hot glue, seen in the demo video and promotional picture used in the `README.md`.  

After fitting the back panel into place, fitting the ultrasonic sensor in place, and connecting the wiring, the piano is complete.  

The development process does not show the development for the wiring, since it was mainly all already taught in class. The showcase video features the wiring in the back. Two speakers were placed inside the piano on either side instead of buzzers for a better and louder sound (and for the potential to add another ultrasonic sensor on the other side which I never got to test).

## Challenges

This is a collection of challenges and solutions that popped up throughout the development process. Many challenges have already been covered in the previous section, but will be collected here for organization.

1. Working with cardboard → Buying proper card
2. Planning the key shape and position → Drafting with replacement panels
3. Holding the keys in place → Diagonal skewer railings
4. Gaps in the card, incorrect measurements, and loosening of hot glue → More hot glue
5. Wires not properly holding in place → Leaving the back open, and forming longer wires to remove strain

## Limitations and Improvements

There are a few limitations (or 'issues') with the final product, that I had no time to improve. I have a video showcasing these issues, but have decided not to link it here, since it isn't edited or made particularly well.  

1. The first note is too close for the sensor to detect, returning a value of around 5 centimeters instead of 1-2.
2. The last note is too close to the panel at the end, resulting in no change in measurement when pressed.
4. The sensor is sensitive, and sometimes detects a key when none is pressed (presumably from the ultrasonic sound pulses bouncing around the enclosure and returning an unwanted value).
5. Even with the railings, the keys can still wobble side to side, with a change of being detected as another key.

Some improvements would be easier to add than others.  

1. More railing along the back of the keys, preventing the wobbling.
2. A button on top to turn on and off the piano.
3. An oscillator with multiple note scales bound to different values of the oscillator, with sound feedback when a new scale has been selected. 

## Final Thoughts

This project was a lot of fun, especially the engineering of the initial idea, and theorizing how I could, without mechanics, make a 'fully functional' piano. I have never worked with electronics before (apart from the fundamentals in physics class in grade 10), and I am satisfied with my growth in working with wires and breadboards, but I think I prefer coding with Python in Tech Basics I 😋

> AI Disclosure: Artificial Intelligence was used nowhere in the design / idea generation process, and only briefly when coding to fix an error, and to supply the frequencies to play different scales for the songs in the project video.  

---
_Wireless Piano_  
2026 juroimoh
