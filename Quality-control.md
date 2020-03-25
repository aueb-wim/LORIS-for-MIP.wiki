## Imaging browser
In the imaging browser we can see all the patient's visits.

![alt text](loris_images/imaging_browser.png)

By clicking on the Links we can get to see the informations of the mri_sequences and its corrensponding visualization.

![alt text](loris_images/image_browser_session.png)

By pressing the header info we can see the metadata of the particular mri sequence

![alt text](loris_images/header_info.png)

## Brainbrowser

By clicking on the image preview the brainbrowser is being opened in a new popup window. So this is the actual tool where the quality control is being performed by a clinicial.

![alt text](loris_images/brainbrowser.png)

By clicking on the images we can see different views
![alt text](loris_images/brainbrowser_moved.png)

There are also some other buttons like changing the color mapping

![alt text](loris_images/spect.png)

or applying a threshold to the pixel value

![alt text](loris_images/threshold.png)

we can even change the resolution

![alt text](loris_images/resolution.png)

## QC Comments

Now by clicking on the qc comments button, we can select some quality control check boxes or write some comments as free text.

![alt text](loris_images/qc_comments.png)

The rest of the options in the popup window are

![alt text](loris_images/qcmore2.png)

![alt text](loris_images/qcmore3.png)

## Data Factory

Now if we are not satisfied with the quality of the mri, we can set the Qc Status as Failed. This will exclude it from the data factory pipeline. Also we would like to point out, that when we import data to Loris we label them automatically as Passed.

![alt text](loris_images/before_save_fail.png)

So after clicking save we can see the updated status has been set to Fail.
![alt text](loris_images/after_save.png)
