I have advice for managing Nutrients in Dart. I created a massive headache for myself by trying to load all nutrients from the 2025 AZOMP mission into one column for each nutrient (nitrate, nitrite, phosphate, silicate, ammonia) and then tried to mark the few events for each that were processed from frozen samples as such. I highly recommend against that. Create separate tabs in your nutrient file and copy your fresh nutrients to one tab, and frozen nutrients to the other, then load them as separate sample types. (when I say sample type I mean the heading it gets in the sample table). 
As and exmpale:
<img width="753" height="131" alt="image" src="https://github.com/user-attachments/assets/8872a3b6-0356-430c-aa9e-ded3c689d23b" />

At some point in the future when we'll probably stop using "sample types" and will just use the Biochem Data Type method (if it's supplied) for the heading. I created sample types because I didn't think a scientist/data manager/data loader would know what data type to use for every single thing they loaded and the sample type was a way for them to create their own heading just to get the data in.
 
So you'll want a nitrate_fresh and nitrate_frozen if you have those mixed types. It's way easier to load them as two separate types.
 
From the Samples page
<img width="54" height="56" alt="image" src="https://github.com/user-attachments/assets/7ec3fc4b-a023-4382-a59f-84113a9db132" />

Choose your sample file:
<img width="1114" height="157" alt="image" src="https://github.com/user-attachments/assets/9c2c52ea-9550-455e-aa29-74f0fbfa395c" />

Frozen nutrients already exist for JC28302, this is an example sample file with Sample type configurations already created:
<img width="1107" height="542" alt="image" src="https://github.com/user-attachments/assets/4781d19a-ffb8-40de-8337-d46a3f275107" />

To create a new sample type, Use the "Add Sample Type" button that appears after the file chooser
<img width="151" height="83" alt="image" src="https://github.com/user-attachments/assets/1382669a-1abc-4bad-88fa-67d623d8a7cb" />

Choose Create a "New Sample Type"
<img width="998" height="147" alt="image" src="https://github.com/user-attachments/assets/a2713019-46ed-4669-a685-f86b22195c58" />

You'll have to create a new sample type for each of the variables in the file. For Nutrients this includes Nitrate, Nitrite, Phosphate, Silicate, and Ammonia. Use Whatever you like for the Short Name and the Name field here. I would recommend using the word "fresh" and "frozen" in the short name to distinguish them, this is the label that will show up on the button at the top of the sample table once all the data has been loaded. If you name both your fresh and frozen nitrate to just 'nitrate' Dart will mix them into one column, which is what I thought I wanted to happen, but in hindsight it was a bad idea. They should be in separate columns.
<img width="1046" height="435" alt="image" src="https://github.com/user-attachments/assets/7cd9f64f-58a9-4c68-a5e2-8980b48bf24c" />
 
Then you setup the rest of the configuration
<img width="1106" height="602" alt="image" src="https://github.com/user-attachments/assets/3860fabd-6ee3-472b-aea7-60e9e887a17e" />

You'll have to do this for each of the columns in the file.