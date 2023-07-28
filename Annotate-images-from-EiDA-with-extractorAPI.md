# Workflow
- User submits a witness
- Verification: did the user send a digitization?
- A flash message informs the user of the delay for receiving the annotations
- [Images are downloaded and IIIF manifest is generated](https://github.com/faouinti/vhs/blob/eida-prod/vhs-platform/vhsapp/utils/iiif/download.py#L29)
- [POST request is sent from EiDA to extractorAPI with manifest link and type of witness as parameters](https://github.com/faouinti/vhs/blob/eida-prod/vhs-platform/vhsapp/utils/iiif/annotation.py#L24)
- API: [images are downloaded](https://github.com/jnorindr/extractorAPI/blob/main/iiif/iiif_downloader.py#L112), [detection is launched](https://github.com/jnorindr/extractorAPI/blob/main/app.py#L23) and [annotation file is generated](https://github.com/jnorindr/extractorAPI/blob/main/yolov5/detect_vhs.py#L25)
- [POST request is sent from extractorAPI to EiDA with annotation file](https://github.com/jnorindr/extractorAPI/blob/main/app.py#L65)
- [Annotations are received and indexed to be displayed for the user](https://github.com/faouinti/vhs/blob/eida-prod/vhs-platform/vhsapp/views.py#L102)

# Settings
## EiDA
In the `.env` file, the `EXAPI` variable must be set with the URL of the API.
```EXAPI="<gpu-api-address>"```

In the settings file `settings.py`, complete the `GPU_PORT` variable so the `GPU_URL` variable can be set.

```
GPU_PORT = 5000
GPU_URL = f"{ENV('EXAPI')}:{GPU_PORT}"
```

## extractorAPI
In the `.env` file, set the `CLIENT_APP_URL` variable with the URL of the app.
```
CLIENT_APP_URL="<url>"
```
# Sending for detection
### IIIF manifest
The user creates a [**witness**](https://github.com/faouinti/vhs/blob/eida-prod/vhs-platform/vhsapp/models/witness.py), fills in the form and submit a digitization (either a PDF file, a IIIF manifest or images).

![Screenshot from 2023-07-25 10-27-57](https://github.com/jnorindr/extractorAPI/assets/106514875/86183d24-fcaa-4571-8187-bcd364835ab7)


The images are downloaded and the **EiDA IIIF manifest is generated**: the request to the API is not sent until all of the images are downloaded, to avoid errors and annotation of incomplete manifests.

## `annotate_wit` function
To send requests to extractorAPI from the EiDA application, we [created an `annotate_wit` function](https://github.com/faouinti/vhs/blob/eida-prod/vhs-platform/vhsapp/utils/iiif/annotation.py#L24). The function sends a **POST request** to the API endpoint `/run_detect`, which launches detection on the images from the digitization.
The request takes as arguments the **URL of the manifest** we want annotated, and the **abbreviation** of the witness type.
The **event** argument is used with the method `.wait()` to ensure the function waits for an [event to be set](https://superfastpython.com/thread-event-object-in-python/) before sending the request to the API – this event will be set when the images from the previous step are all downloaded.
```
def annotate_wit(event, witness_id, wit_abbr=MS_ABBR, version=MANIFEST_AUTO):
   wit_type = MS if wit_abbr == MS_ABBR else VOL

   api_endpoint = f"{GPU_URL}/run_detect"

   manifest_url = (
       f"{VHS_APP_URL}/{APP_NAME}/iiif/{version}/{wit_type}/{witness_id}/manifest.json"
   )
   data = {"manifest_url": manifest_url, "wit_abbr": wit_abbr}

   event.wait()
   requests.post(url=api_endpoint, data=data)

   return log(f"Witness {witness_id} sent for diagram extraction")
```
## Automating the annotation request
To launch annotation automatically after the user submits a digitization, we added a **background task** to the save method of **Manifests, Pdf and Image objects**.
We use **threading** to avoid an interruption of the other tasks of the app while waiting for a response to the request.

### User submitted a IIIF manifest
For manifests, we modified the [save method of the **ManifestManuscript** and the **ManifestVolume** classes](https://github.com/faouinti/vhs/blob/eida-prod/vhs-platform/vhsapp/models/digitization.py#L283). Ideally, we would have a unique save method for both types.

An **event object** is created and can be passed through the various **threads**: the first thread `t` calls the function [`extract_images_from_iiif_manifest`](https://github.com/faouinti/vhs/blob/eida-prod/vhs-platform/vhsapp/utils/iiif/download.py#L20) to **download images** and **set the event** when the function is done running.

```
def extract_images_from_iiif_manifest(manifest_url, witness_ref, event):
   """
   Extract all images from an IIIF manifest
   """
   downloader = IIIFDownloader(manifest_url, witness_ref)
   downloader.run()
   event.set()
```

`event.set()` returns a boolean value: event is `True` when the function has **run to its completion**. Because we used an `event.wait()` in the `annotate_wit` function, it cannot run unless this value is `True`.

When the image extraction is done and the event is set, the thread `t2` starts, therefore **sending the newly generated manifest to the API for annotation**.

```
class ManifestManuscript(Manifest):
   manuscript = models.ForeignKey(Manuscript, on_delete=models.CASCADE)

   def save(self, *args, **kwargs):
       # Call the parent save method to save the model
       super().save(*args, **kwargs)

       event = threading.Event()

       # Run the async extraction of images from an IIIF manifest in the background using threading
       t = threading.Thread(
           target=extract_images_from_iiif_manifest,
           args=(
               self.manifest,
               f"{MS_ABBR}{self.manuscript.id}",
               event,
           ),
       )
       t.start()

       t2 = threading.Thread(
           target=annotate_wit,
           args=(
               event,
               f"{self.manuscript.id}",
               f"{MS_ABBR}",
           ),
       )
       t2.start()
```

### User submitted a PDF file
For PDF files, the process is the same as for manifests.
The **event** is set at the end of the [`pdf_to_img` function](https://github.com/faouinti/vhs/blob/eida-prod/vhs-platform/vhsapp/utils/functions.py#L69), when all pages are converted to images.

```
def pdf_to_img(event, pdf_name):
   """
   Convert the PDF file to JPEG images
   """
   pdf_path = f"{BASE_DIR}/{MEDIA_PATH}/{pdf_name}"

   # e.g. pdf_name = "volumes/pdf/filename.pdf" => "filename"
   pdf_name = pdf_path.split("/")[-1].split(".")[0]
   pdf_info = pdfinfo_from_path(pdf_path, userpw=None, poppler_path=None)
   page_nb = pdf_info["Pages"]
   step = 2
   try:
       for img_nb in range(1, page_nb + 1, step):
           batch_pages = convert_from_path(
               pdf_path,
               dpi=300,
               first_page=img_nb,
               last_page=min(img_nb + step - 1, page_nb),
           )
           for page in batch_pages:
               save_img(page, f"{pdf_name}_{img_nb:04d}.jpg")
               img_nb += 1
       event.set()
   except Exception as e:
       log(f"[pdf_to_img] Failed to convert {pdf_name}.pdf to images:\n{e}")
```

The [save method of the Pdf class](https://github.com/faouinti/vhs/blob/eida-prod/vhs-platform/vhsapp/models/digitization.py#L141) was modified to start a second thread when the function has run.

```
class Pdf(Digitization):
   class Meta:
       verbose_name = "PDF File"
       verbose_name_plural = "PDF Files"
       abstract = True  # TODO: make this class not abstract

   def __str__(self):
       return self.pdf.name

   def save(self, *args, **kwargs):
       # Call the parent save method to save the model
       super().save(*args, **kwargs)
       # Run the PDF to image async conversion task in the background using threading
       # t = threading.Thread(target=self.to_img())

       event = threading.Event()

       t = threading.Thread(target=pdf_to_img, args=(event, f"{self.pdf.name}",))
       t.start()

       t2 = threading.Thread(
           target=annotate_wit,
           args=(
               event,
               f"{self.volume.id if 'vol' in self.pdf.name else self.manuscript.id}",
               f"{VOL_ABBR if 'vol' in self.pdf.name else MS_ABBR}",
           ),
       )
       t2.start()
```

### User submitted images

```
def save(self, *args, **kwargs):
   if self.image:
       img = Image.open(self.image)
       # Check if the image format is not JPEG
       if img.format != "JPEG":
           # Convert the image to JPEG format
           self.image = convert_to_jpeg(self.image)
   # Call the parent save method to save the model
   super().save(*args, **kwargs)

   event = threading.Event()

   t = threading.Thread(
       target=annotate_wit,
       args=(
           event,
           f"{self.volume.id if 'vol' in self.image.name else self.manuscript.id}",
           f"{VOL_ABBR if 'vol' in self.image.name else MS_ABBR}",
       ),
   )
   t.start()
```

# Receiving annotations
For the annotations to be returned **from extractorAPI to the EiDA application** after detection, we create an [endpoint](https://github.com/faouinti/vhs/blob/be9d44c570e5eda11a191657d0799668f62b0de4/vhs-platform/vhs/urls.py#L72).

```
path(
   f"{APP_NAME}/<str:wit_type>/<int:wit_id>/annotate/",
   receive_anno,
   name="receive-annotations",
),
```

The endpoint calls the [function `receive_anno`](https://github.com/faouinti/vhs/blob/be9d44c570e5eda11a191657d0799668f62b0de4/vhs-platform/vhsapp/views.py#L102) which receives a **text file** from a **POST request from extractorAPI**.  When the file is received, [**if it is a text file**](https://github.com/faouinti/vhs/blob/be9d44c570e5eda11a191657d0799668f62b0de4/vhs-platform/vhsapp/utils/iiif/annotation.py#L455C5-L455C20), its content is written in a file in the annotation directory. If the file already exists, the content is rewritten.
When the annotation file is saved, the annotations are indexed by the [function `index_anno`](https://github.com/faouinti/vhs/blob/be9d44c570e5eda11a191657d0799668f62b0de4/vhs-platform/vhsapp/utils/iiif/annotation.py#L47). 

```
def receive_anno(request, wit_id, wit_type):
    if request.method == "POST":
        # TODO: vérification du format des annotations reçues
        annotation_file = request.FILES["annotation_file"]
        file_content = annotation_file.read()

        if check_anno_file(file_content):
            anno_path = f"{BASE_DIR}/{MEDIA_PATH}/{MS_ANNO_PATH if wit_type == 'manuscript' else VOL_ANNO_PATH}"
            try:
                with open(f"{anno_path}/{wit_id}.txt", "w+b") as f:
                    f.write(file_content)

            except Exception as e:
                log(
                    f"[receive_anno] Failed to open received annotations for {wit_type} #{wit_id}: {e}"
                )

            manifest_url = (
                f"{VHS_APP_URL}/{APP_NAME}/iiif/v2/{wit_type}/{wit_id}/manifest.json"
            )
            try:
                index_anno(manifest_url, wit_type, wit_id)
            except Exception as e:
                log(
                    f"[receive_anno] Failed to index annotations for {wit_type} #{wit_id}: {e}"
                )

            return JsonResponse({"message": "Annotation received and indexed."})

        else:
            return JsonResponse(
                {"message": "Invalid request. File is not a text file."}, status=400
            )
    else:
        return JsonResponse({"message": "Invalid request."}, status=400)
```

# Indexing annotations
The [function `index_anno`](https://github.com/faouinti/vhs/blob/be9d44c570e5eda11a191657d0799668f62b0de4/vhs-platform/vhsapp/utils/iiif/annotation.py#L47) launches the indexation of the annotations, to go from a **text file to an annotated manifest**. 
A **GET request** is sent to retrieve the JSON content of the manifest, which is sent to the **annotation server** through a **POST request**. 

```
def index_anno(manifest_url, wit_type, wit_id):
   try:
       manifest = requests.get(manifest_url)
       manifest_content = manifest.json()
   except Exception as e:
       log(f"[index_anno]: Failed to load manifest for {wit_type} n°{wit_id}: {e}")

   requests.post(f"{SAS_APP_URL}/manifests", json=manifest_content)

   try:
       requests.get(f"{VHS_APP_URL}/{APP_NAME}/iiif/v2/{wit_type}/{wit_id}/populate/")
   except Exception as e:
       log(f"[index_anno]: Failed to index {wit_type} n°{wit_id}: {e}")
```