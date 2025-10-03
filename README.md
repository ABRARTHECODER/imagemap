# Ex04 Places Around Me
# Date:03/10/2025
# AIM
To develop a website to display details about the places around my house.

# DESIGN STEPS
## STEP 1
Create a Django admin interface.

## STEP 2
Download your city map from Google.

## STEP 3
Using <map> tag name the map.

## STEP 4
Create clickable regions in the image using <area> tag.

## STEP 5
Write HTML programs for all the regions identified.

## STEP 6
Execute the programs and publish them.

# CODE
```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>CHENNAI MAP</title>
</head>
<body>
    <center><h1>MOHAMED ABRAR M (25009852)</h1>
<img src="images/map.png" usemap="#image-map"></center>

<map name="image-map">
    <area shape="rect" alt="Allen institute" title="ALLEN Career Institute" href="allen.html" coords="70, 400, 350, 470">
     <area alt="museum" title="museum" href="museum.html" coords="1074,427,1123,456" shape="rect">
    <area alt="port" title="port" href="port.html" coords="1259,77,22" shape="circle">
    <area shape="rect" alt="Sri Kalikambal Kamateswarar Devasthanam" title="Sri Kalikambal Kamateswarar Devasthanam" href="temple.html" coords="1055,162,1164,228" >
   <area  alt="h2f" title="h2f" href="h2f.html" coords="375,369,22" shape="circle">
</body>
</html>

allen.html

<html>
    <head>
        <title>Allen coaching centre</title>
    </head>
    <body bgcolor="pink">
        <img src="images/allen.png" width="100%" height="50%">
        <center>
        <h1>Allen</h1>
         </center>
        <h4>Allen Career Institute (commonly referred to as ALLEN) is a well-known Indian coaching institute, widely recognized for its preparatory courses for competitive entrance examinations.

Here is a general description:

* **Primary Focus:** ALLEN primarily focuses on preparing students for highly competitive national entrance exams in India, most notably:
    * **NEET-UG (National Eligibility cum Entrance Test - Undergraduate):** For admission to undergraduate medical and dental courses.
    * **IIT-JEE (Main and Advanced):** For admission to premier engineering colleges, including the Indian Institutes of Technology (IITs).
* **Foundation Courses:** The institute also offers "Pre-Nurture & Career Foundation" courses for students in classes 6th to 10th to build strong fundamentals for future competitive exams and Olympiads.
* **Origin and Presence:**
    * It was **founded in 1988** in **Kota, Rajasthan, India**, which has become a major hub for competitive exam coaching.
    * It has since grown into a large organization with a presence in numerous cities across India, offering both **classroom and online (digital) programs.**
* **Reputation:** ALLEN has built a significant reputation over the years, largely based on its consistent record of producing top rankers in both the JEE and NEET examinations, often achieving All India Ranks (AIR) 1, 2, and 3 from its classroom programs.
* **Methodology:** The coaching is typically characterized by a structured curriculum, comprehensive study materials, regular test series, and a highly competitive learning environment.</h4>
       
    </body>
</html>

h2f html

<html>
    <head>
        <title>Health to fit centre</title>
    </head>
    <body bgcolor="cyan">
        <img src="images/health2fit.png" width="100%" height="50%">
        <center>
        <h1>H2F</h1>
         </center>
        <h4>Primary Service Focus (Chiropractic and Beyond): The center specializes in a holistic, non-surgical approach to treating musculoskeletal and spinal issues. The core services often include:

Chiropractic: Spinal adjustments and manipulation to improve alignment and nerve function.

Osteopathy: A manual therapy focusing on the body's musculoskeletal framework to improve health across all systems.

Advanced Physiotherapy: Movement, exercise, and manual therapy to help people recover from injury, illness, or disability, focusing on pain management and joint mobility.

Other Treatments: They commonly offer services for a range of conditions, such as:

Spinal Disorders (like PIVD)

Orthopaedic Physiotherapy

Sports Fracture Rehabilitation

Philosophy: The approach is typically non-invasive, aiming to alleviate pain, improve mobility, and enhance the body's natural healing process, often helping patients avoid surgery or reliance on medicine.

Location: The facility is prominently located in Chennai (e.g., in areas like Purasawalkam and Kilpauk).

Reputation: Reviews often highlight the expertise of the practitioners, the friendly and professional nature of the staff, and a result-oriented approach to treatment.</h4>
       
</body>
</html>

musuem html

<html>
    <head>
        <title>Museum</title>
    </head>
    <body bgcolor="red">
        <img src="images/museum.png" width="100%" height="50%">
        <center>
        <h1>Chennai egmore museum</h1>
         </center>
        <h4>The "Chennai Museum" most commonly refers to the Government Museum, Chennai, also historically known as the Madras Museum.

It is a prestigious and comprehensive institution and holds the distinction of being the second oldest museum in India (after the Indian Museum in Kolkata), established in 1851.

Here are the key details about the museum:

Location and Complex
Location: Situated in the Egmore neighborhood of Chennai on Pantheon Road.

The Complex: The museum is a vast complex spread over 16.25 acres, known as the Pantheon Complex. It consists of six independent buildings and houses several other institutions, including the Connemara Public Library (a heritage building) and the Museum Theatre (a 19th-century venue for performances).

Architecture: The buildings, particularly the National Art Gallery, showcase the distinctive Indo-Saracenic style of architecture.

Key Collections and Galleries
The museum is a multi-disciplinary institution with over 46 galleries dedicated to a wide array of fields:

Archaeology (Bronze Gallery): This is arguably the most famous part of the museum. It houses one of the world's largest collections of South Indian Bronze sculptures, particularly the exquisite Nataraja and other deities from the Chola period (9th to 13th centuries).

Archaeology (Stone Sculptures): Features remarkable artifacts, including the famous marble sculptures from the Amaravati Stupa (2nd century AD), as well as Hindu, Jain, and Buddhist sculptures.

Numismatics: It has a rich collection of ancient coins from various Indian dynasties and also boasts one of the largest collections of Roman antiquities (especially coins) outside of Europe.

National Art Gallery: Displays rare paintings from various schools of Indian art, including Tanjore paintings, Mughal and Rajput miniatures, and works by artists like Raja Ravi Varma.

Natural History: Includes detailed sections on Zoology, Botany, and Geology, with exhibits on animal specimens, fossils, and economic geology.

Anthropology: Galleries dedicated to pre-history, arms and armor, traditional musical instruments, folk art, and the ethnology of tribal communities in South India.

Children's Museum: A separate building with interactive exhibits on technology, science, and a popular doll section, making the complex highly family-friendly.

Visitor Information (General)
Working Days: Typically open from Saturday to Thursday.

Closed: Every Friday and on major national holidays (like Republic Day, Independence Day, and Gandhi Jayanti).

Timings: Generally 9:30 AM to 5:00 PM (or 10:00 AM to 5:00 PM, depending on the source; checking the official website for the latest hours is always recommended).

Entry Fee: Fees are nominal for Indian citizens but higher for foreign tourists, with separate charges for still and video cameras.</h4>
       
    </body>
</html>

port html

<html>
    <head>
        <title>Port</title>
    </head>
    <body bgcolor="tomato">
        <img src="images/port.png" width="100%" height="50%">
        <center>
        <h1>Chennai port</h1>
         </center>
        <h4>The Chennai Port, officially known as the Chennai Port Authority (and formerly as Madras Port Trust), is one of India's most important and historic maritime facilities.

Here is a description of its key features and significance:

1. Historical Significance
Third Oldest Major Port: With official commercial operations commencing in 1881, it is the third-oldest of the 12 major ports in India.

Artificial Harbour: It is an artificial, all-weather port built on the Coromandel Coast of the Bay of Bengal, which was necessary due to the lack of a natural harbor along this coast.

Economic Driver: The port's establishment and growth have been a primary factor in the economic development of Tamil Nadu and the manufacturing boom in South India, directly contributing to the growth of Chennai city.

2. National and Regional Importance
Container Hub: It is the second largest container port in India (after JNPT in Mumbai) and the largest port in the Bay of Bengal region.

Gateway to South India: Its strategic location makes it a critical gateway for trade, connecting the industrial hinterlands of Tamil Nadu, South Andhra Pradesh, and parts of Karnataka to global shipping routes, especially those to East Asia and Europe.

Major Cargo Handler: The port handles a massive volume and variety of cargo, with a focus on containerized goods.</h4>
       
    </body>
</html>

temple html

<html>
    <head>
        <title>Temple</title>
    </head>
    <body bgcolor="green">
        <img src="images/temple.png" width="100%" height="50%">
        <center>
        <h1>Sri Kalikambal Kamateswarar Devasthanam</h1>
         </center>
        <h4>The Sri Kalikambal Kamateswarar Devasthanam is one of the most historically significant and spiritually vibrant Hindu temples in Chennai. It is particularly famous for its connection to a Maratha king and a national poet.


1. Location and Deities
Location: The temple is situated in the bustling commercial hub of George Town (specifically on Thambu Chetty Street and near Parry's Corner).

Deities: The main deities are:

Goddess Kalikambal (Kamakshi): The presiding deity, an avatar of Goddess Parvati. She is notably worshipped in a Shanta Swaroopa (calm and peaceful) form, believed to have replaced a fiercer Ugra form earlier.


Lord Kamadeswarar: The form of Lord Shiva worshipped alongside the Goddess. The main shrine features the goddess facing the West, a unique and powerful orientation.


2. Historical Significance and Relocation
Original Site: The temple was originally located closer to the seashore at the site where the British East India Company later constructed Fort St. George.

Relocation: Due to the construction of the fort, the temple was relocated to its present site on Thambu Chetty Street around 1640 CE. This historical tie is why the Goddess is sometimes referred to as Kottai Amman (Fort Goddess).


Shivaji's Visit: A famous historical event associated with the temple is the visit of the Maratha warrior-king, Chhatrapati Shivaji, who is believed to have worshipped the Goddess here incognito on October 3, 1677. The temple premises house an image commemorating this event.


Subramaniya Bharathi: The great Tamil poet and freedom fighter, Subramaniya Bharathi, was a frequent visitor to the temple during his time in Chennai and is said to have composed his famous devotional song, "Yadumaki Ninrai Kali," in praise of the deity.

3. Architecture and Features
Architectural Style: The temple features typical South Indian Dravidian architecture, adorned with an impressive and colorful Rajagopuram (main tower) that was added in the 1980s.

Unique Features:

The Arthameru, a mystical geometric diagram (Yantra), is believed to have been consecrated at the foot of the main deity's idol.

The Kinni Ther (Brass Cup Chariot), a special chariot used during its annual festival (Brahmotsavam in the Tamil month of Vaikasi), is a traditional highlight.

A separate shrine for Lord Kubera (the God of Wealth) attracts local merchants and traders, who venerate Kalikambal as a goddess of prosperity and success in commerce.

4. Visiting Information
Timings: The temple is generally open in two sessions: Morning (around 5:00/6:00 AM to 12:00 PM/1:00 PM) and Evening (around 4:00 PM to 9:00 PM). Tuesdays and Fridays are often the busiest days.


Access: It is easily accessible due to its central location, being close to the Chennai Beach railway station and Parry's Corner bus stand.

Significance: It remains a deeply spiritual place and a must-visit historical and cultural landmark in North Chennai.</h4>
       
    </body>
</html>

```
# OUTPUT
![alt text](<readme img/Screenshot 2025-10-03 133533.png>)
![alt text](<readme img/Screenshot 2025-10-03 133605.png>)
![alt text](<readme img/Screenshot 2025-10-03 133628.png>)
![alt text](<readme img/Screenshot 2025-10-03 133653.png>)
![alt text](<readme img/Screenshot 2025-10-03 133723.png>)
![alt text](<readme img/Screenshot 2025-10-03 133747.png>)
# RESULT
The program for implementing image maps using HTML is executed successfully.
