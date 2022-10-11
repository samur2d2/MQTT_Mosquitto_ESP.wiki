## This Wiki will show you how to Install and config the Mosquitto Broker on Windows.
### Download:
On your browser, search for `mosquitto broker download` ([Link](https://mosquitto.org/download/))

![image](https://user-images.githubusercontent.com/82621923/195159583-eabe863b-a02e-4b40-9f2b-27cd0bbd110c.png)

I'm using a Windows SO, so I'll click to download the compatible version (w.x64)

![image](https://user-images.githubusercontent.com/82621923/195159861-d836b5ac-7844-498c-a4da-3d799065f711.png)

After downloading, run the file as administrator:

![image](https://user-images.githubusercontent.com/82621923/195160308-c12ffac3-7ebc-4843-9c3f-120416cb943b.png)

Click `Next`

![image](https://user-images.githubusercontent.com/82621923/195160415-2da7a2c2-17a8-447f-94bb-7b47947ff4a0.png)

Click `Next`

![image](https://user-images.githubusercontent.com/82621923/195160463-1582af30-c1ce-49a9-97fa-f3f52e237c51.png)

Click `Install`

![image](https://user-images.githubusercontent.com/82621923/195160640-c3548b09-8c46-4d19-bc11-9f0141cdf952.png)

Click `Finish`

The installation is complete. Now go to `C:\Program Files\mosquitto` and look for `mosquitto.conf`.

![image](https://user-images.githubusercontent.com/82621923/195161142-f5c814b0-9f66-4b76-afda-24d69583088c.png)

Click with the _mouse right button_ and go to `Properties`.

Then go to `Security > Edit... > Add... > Advanced > Locate Now`.

![image](https://user-images.githubusercontent.com/82621923/195161786-57cca436-f7b5-4359-997c-7d0683977d5d.png)

In the Search results, look for `ALL` and select it. Click `OK`. And Apply your changes.

![image](https://user-images.githubusercontent.com/82621923/195161987-9fb00b48-63c8-4787-922c-c2e6cc67ff5e.png)

Remermber to set the `full access` when you're applying.

![image](https://user-images.githubusercontent.com/82621923/195164422-e184f766-3b52-4b92-bef7-7d03fc89ac67.png)

Now, run your mosquitto.conf with your text editor.

![image](https://user-images.githubusercontent.com/82621923/195162340-4e8424c3-ee73-4e12-b4e0-157d353786cf.png)

Press `CTRL+F` and look for `listener`.

![image](https://user-images.githubusercontent.com/82621923/195163220-855a8441-b90e-434c-a47c-514d9a827dd1.png)

When you find it, remove the "#" and add your open port (I use 1883).

![image](https://user-images.githubusercontent.com/82621923/195163490-b5818b06-925b-4d08-ab76-9179e73d6488.png)

Then search for `allow_anonymous`.

![image](https://user-images.githubusercontent.com/82621923/195163759-5c2f4359-7515-4421-ac37-434d37018df4.png)

Remove the "#" and change the state to `TRUE` (using true you dont need to use an user and password. Its a good way to test your projects)

![image](https://user-images.githubusercontent.com/82621923/195164649-704a3f6d-6047-49d8-8e78-d5918b7065da.png)

`If you want to see how to config the broker with an user and password, roll to the end of the page`.

Save the file.

Now lets open our broker. Run your terminal as adm.

![image](https://user-images.githubusercontent.com/82621923/195165441-e84d93d3-194f-4a2c-8984-073087cc64eb.png)

`To open one folder, use cd folder`
`To go back one folder, use cd..`
`To list all files in your folder, use dir`

Type cd.. untill you get at C: folder.

![image](https://user-images.githubusercontent.com/82621923/195165876-72bbffe2-cb12-4f0c-8f7e-0ddf5d400ee4.png)

Type dir and look for `Program files`.

![image](https://user-images.githubusercontent.com/82621923/195166086-b3f8f938-74ba-40b1-a87e-b03feee4ad7d.png)

![image](https://user-images.githubusercontent.com/82621923/195166126-ff990d85-beec-4806-bd10-bd120ad0bc10.png)

![image](https://user-images.githubusercontent.com/82621923/195166267-d9c86d94-bae4-4a5b-950b-17dd50b4f1b2.png)

![image](https://user-images.githubusercontent.com/82621923/195166307-f64dddec-0595-468f-8782-2b362114968c.png)

Now you're at the mosquitto folder. You can use dir to list the files.

Use the `net start mosquitto` command to start your broker.

![image](https://user-images.githubusercontent.com/82621923/195166533-f30aca83-ae9b-4bca-8ddc-48e855e07091.png)

Now, go click [here](https://github.com/samur2d2/MQTT_Mosquitto_ESP/wiki/Python-Code-to-Publich-on-Broker) to see how to use a python code as publisher

And click [here](https://github.com/samur2d2/MQTT_Mosquitto_ESP/wiki/Python-Code-to-Subscribe-to-a-Broker) to see how to use a python code as subscriber

If it all works, you will see this: a program sending and other receiving

![image](https://user-images.githubusercontent.com/82621923/195167209-43fa67bf-a6c2-4424-9629-3a2123d450bf.png)

## Broker config with user and password