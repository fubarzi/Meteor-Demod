# Meteor Demod: full tutorial

This guide takes you from a new installation to a saved Meteor M2-3 or M2-4 image. **FILE → Instructions** opens the detailed reference guide.

## 1. Prepare the receiver

You need a Windows PC, a supported SDR, and an antenna for the 137 MHz weather-satellite band. Connect the antenna before starting a pass. Meteor Demod supports RTL-SDR V3/V4, Airspy, HackRF and SDRplay RSP receivers.

1. Connect the SDR to the PC.
2. For an RTL-SDR or HackRF that Windows does not recognise correctly, open **EDIT → OPEN USB DRIVER SETUP**. In Zadig, select the SDR itself and install WinUSB. Do not select an unrelated USB device.
3. For SDRplay, install the SDRplay Hardware API separately, then use **Refresh SDRs** on RECEIVE. Airspy usually works with its Windows driver.
4. If you use an externally powered amplifier, leave **Enable bias tee** off. Turn it on only when your connected amplifier supports the receiver's bias power. Power an amplifier through one input at a time.

## 2. Set your home station

Open **STATION → Set home grid square…** and enter your Maidenhead grid, such as `QF56OC`. Set your station altitude in metres through **STATION → Set station altitude…**. The grid controls pass predictions, the map's home marker, the day/night sky, and the current temperature. The temperature refreshes every 15 minutes when online; choose Celsius or Fahrenheit in STATION.

Press **UPDATE TLE** on either world map to fetch current orbital elements. You can use cached elements if you are offline, but pass times become less reliable as they age. The Pass List shows M2-3 and M2-4 passes that reach at least 10° above your station; lower passes are hidden. It shows the predicted peak elevation and the next pass separately from later passes.

Automatic capture has its own minimum *peak* elevation, 15° by default. Passes that peak between 10° and that minimum appear in the list but are skipped automatically. To change it, open **STATION → Open pass settings (.ini)** and edit `[station] min_elevation`. Save the file; Meteor Demod applies it while running. An accepted automatic pass starts and ends at the 10° range boundary.

## 3. Choose the signal settings

On **RECEIVE**, select **Satellite: Auto** to accept either Meteor M2-3 or M2-4, or choose one satellite. Choose your receiver and its device. Use the refresh button beside Device if you plugged it in after opening the app.

The normal LRPT frequency is **137.900 MHz**. **Symbol rate: Auto** tries 80k and 72k; select a specific rate if you know it. Symbol rate is different from SDR sample rate. The default sample rate depends on the receiver. Set the sample rate before recording, because it stays fixed during a capture.

Start with a moderate gain. If **OVERLOAD** appears or the IQ input shows clipped samples, lower the gain. Frequency correction is for a receiver whose tuning is consistently offset. The spectrum and waterfall show live RF activity when connected.

## 4. Receive a pass

For unattended reception, leave **AUTO ON** enabled. After the home grid and SDR are set, the app waits for an eligible pass, records the IQ signal while the satellite is in range, decodes it, and returns to standby. **Connect** is an optional live RF monitor; automatic capture does not require it.

For a manual pass, choose the satellite and press **START CAPTURE** shortly before it enters range. Press **STOP** after the pass to start final decoding. Manual capture is not limited by the automatic peak-elevation setting. Allow the decoder to finish before judging the result.

The **LIVE WORLD TRACKER** shows both satellites, their ground tracks, the home marker and 10° range rings. **CENTER HOME** returns the map to your station. The **DEMODULATOR** panel reports Viterbi and frame status. A strong spectrum signal alone is not a decoded image: **LOCKED** appears only when the decoder reports frame sync. Use **EVENT LOG** for pass and error messages.

During a good capture, **RECEIVED IMAGE** may show a partial preview. Using the pass time and your home grid, it shows MCIR in daylight or the decoded infrared channel 4 or 5 at night. The original raw channel remains in the pass folder and image list. Channel 4 infrared remains in EDIT IMAGE when fewer looks are shown. If the pass saved CADU but no channel PNG, no enhancement can be displayed until the CADU is decoded into an image. If it remains **WAITING FOR SATELLITE**, check the Event Log, signal level, antenna, frequency and symbol rate. A pass can produce a signal without enough valid frames to make an image.

## 5. Open and improve an image

Go to **IMAGES** and choose a received picture from the IMAGE list, or press **OPEN…** for a PNG, JPG, TIFF or CADU file. Use **FIT**, **100%** and the mouse wheel to inspect it. **ROTATE 180°** corrects an image that is upside down.

Select a look in **EDIT IMAGE** to preview a colour or infrared enhancement. Some looks need channels or calibration that a particular pass did not receive; the list only shows looks supported by the selected pass. Reprocessing a CADU can take longer than a local colour adjustment. Choose **SHOW ALL LOOKS** or **ADVANCED TOOLS** to see more choices, including individual channels, manual RGB assignments and channel equalization.

For a night pass, choose **Night Time Fire Detection (transparent)** to see possible hot pixels in red on the 10.8 µm thermal image. It needs decoded channels 4 and 5 plus the saved CADU. If channel 5 is missing, this look stays hidden. The red pixels are possible detections and can include noise.

Use **CITIES** and **BORDERS** for map overlays on a geolocated decoded image. Adjust **CITY NAME SIZE**, **MAP X** and **MAP Y** if labels need resizing or positioning. These overlays remain available when you change looks, including mosaic looks, when the source pass has the needed location data. An unrelated imported picture may not have that data.

**RESIZE IMAGE** lets you drag the picture to change its width or height; **MORE → Reset image proportions** restores the original shape. To keep only a region, select **CROP IMAGE**, drag a rectangle over the picture, then press **SAVE CROP**. The cropped PNG is saved beside the pass; the original stays available. Select **CROP IMAGE** again to cancel crop mode. **MORE → Fix missing scan lines…** estimates missing rows in a separate file without replacing the original observations.

When the preview is right, press **SAVE A COPY** and choose a PNG filename and folder. This saves the displayed enhancement, orientation, overlays and proportions. Selecting a look alone does not save it. The source decoder products remain available.

## 6. Make a mosaic

After a geolocated RGB 124 pass, Meteor Demod can update a daily composite in `Pictures\Meteor Demod\Mosaics`. On IMAGES, use **MORE → Show latest composite** to open it. For a custom mosaic, choose **MORE → Combine passes…**, select at least two nearby decoded passes, then **BUILD MOSAIC**. The passes need scan timing and orbit metadata; ordinary image files alone cannot be positioned on the shared map.

Select a mosaic look in EDIT IMAGE. Simple looks such as Auto Contrast, Vivid Colour, Sharpen and Black & White work on the saved mosaic itself. Channel-based looks need the original decoded passes and their required channels. Press **SAVE A COPY** to export the look you previewed.

## 7. Decode an existing recording

Use the **EDIT** tab to select a recorded IQ or CADU file. For raw IQ, verify its recorded satellite, sample rate and sample format before pressing **DECODE FILE**. WAV files provide their sample rate and 8/16-bit format in the file header. CADU starts at the frame-decoding stage, so IQ settings do not apply. The app opens the resulting picture in IMAGES when decoding finishes. Imported recordings are left untouched.

## Where files and settings go

Decoded images, CADU frames and logs go to `Pictures\Meteor Demod` by default; change the output location on EDIT. Mosaics go into its `Mosaics` folder. Temporary IQ captured by the app is removed after final decoding; imported IQ is not deleted. Station, receiver, map, panel and image preferences are saved for the next launch. Use **FILE → Instructions** for the detailed reference, or **FILE → About** for the installed version.
