Welcome to the imageset-editor wiki!

## download
[windows-x86_64-py3.12](https://github.com/jaguar-ninja/imageset-editor/releases/download/v1.0.1/imageset-editor_windows_64bit_py3.12.7.exe)
## config
The app will load config from `./config.yaml`, and the content as follow:
```yaml
# repo dir, "./repo" by default
repo_dir: "/path/to/imageset/repo"
# host, "localhost" by default
host: "localhost"
# port: 1420 by default
port: 1420
# save image format. "JPEG" or "PNG". "JPEG" by default.
image_ext: "JPEG"
```

## create new imageset and upload images
in the start page, click the new button and then input the imageset name. A empty imageset has been created. The app will automatically jump.
![create](https://github.com/user-attachments/assets/c2b6f362-f691-4f9c-9db9-61bb8684be7d)

click `ADD TRAIN CONCEPT` button and input concept name and repeat to create a concept. You can leave the "load images from directory" empty to add images later.
![addconcept](https://github.com/user-attachments/assets/0a152c35-22a4-4d5f-848d-94bf0333c2e8)

click the concept you just created. after jumping to the detail page, click the add button in the toolbar, drag images to the dialog and click "finish" button.
![addimages](https://github.com/user-attachments/assets/def62ab2-9aee-4c19-9894-4164d092c8b0)


click "explore imageset" to package your imageset. And click "open in file explore" to open your imageset in file explore.

![explore](https://github.com/user-attachments/assets/ceadd095-30eb-4930-9357-52eab5473014)

The directory structure of the imageset in the file explorer is as follows. `src` contains the train dataset and `reg` contains the regular dataset.
```
imageset-<imageset name>
  src
    <repeat>_<concept name>
      000000.jpeg
      000001.jpeg
      ......
    <repeat>_<concept name>
      000000.jpeg
      000001.jpeg
      ......
  reg
    <repeat>_<concept name>
      000000.jpeg
      000001.jpeg
      ......
    <repeat>_<concept name>
      000000.jpeg
      000001.jpeg
      ......  
```



## remove duplicate images
In general, the first step taken with a dataset is to remove duplicate images. click the "detect duplicate images" button in the toolbar, the app will detect all similar images. 
For each group of similar images, the application will default to selecting all images except the one with the largest size. Clicking the delete button will remove all the selected images. **It’s important to note that the application uses a hash algorithm to identify similar images, which may lead to hash collisions. You need to verify whether each group of similar images is indeed similar. And remember to click the refresh button to reload images**

![duplicate](https://github.com/user-attachments/assets/c556d54f-9dc9-4289-bb73-6acc3d06538c)
## select images
click the "create selection" button to select images. click images to select, after selecting all images, click the "create" button and the input selection name to create a selection.



![create-selection](https://github.com/user-attachments/assets/bb703b94-ebf6-42a9-9ba5-e33b2f7a603d)

## cut images
This app can cut images at once, like [birme](https://www.birme.net/?).
just select a selection and click the "cut" button. And then select an aspect, like "1:2", adjust each image and finally click the "cut" button.


![cut-images](https://github.com/user-attachments/assets/305fe398-b3ac-4118-8d84-1405e1872403)

also, you can cut only one image at one time. just click the image you want to cut and the click the "cut" button.

![cut-one](https://github.com/user-attachments/assets/a429e818-e883-4534-883d-b83eb1252b51)

## upscale images
click the "upscale" button to upscale images. You need to input width and height. 
The application will maintain the aspect ratio of the images and resize them based on the input width and height. The application will ignore images that are already larger than the specified width and height.
![upscale](https://github.com/user-attachments/assets/9fede93c-89b1-4abd-858d-869a6f1b5c8c)

## flip images
click "flip" button to flip images.
![flip](https://github.com/user-attachments/assets/e856f7e3-0e35-4b85-b69b-20ae88a72fcc)

## tagger images
click the "tagger" button to tagger images.
![tagger](https://github.com/user-attachments/assets/b7fb9a53-a02a-4856-afd3-d15a71e4bee2)


## edit tags
double click the tag to change tag content, click close icon to delete tag, click add icon to add tag.

in "Common Tags", the tags are the **intersection **of the tags for all images. You can change tag content, delete tag and add new tag. These modifications will apply to all images. **This means that if you add a tag, all images will receive that tag; if you delete a tag, all images will lose that tag; and if you modify a tag, the corresponding tag for all images will be updated.**

in "Total Tags", the tags are the **union **of the tags for all images, you can change tag content and delete tag.**This means that if you delete a tag, all images containing that tag will remove the corresponding tag; if you modify a tag, all images containing that tag will update the corresponding tag.**

![edit-tags](https://github.com/user-attachments/assets/820f6217-2ab7-4cee-98ac-46b3062dcdcf)

click image to open it, and then you can edit tags for this image.
![edit-tag-one](https://github.com/user-attachments/assets/d70a1068-297b-4feb-b217-da1e962a984b)


## select and filter

click the "create selection" button to create a selection. In this page, you can filter images with tags.
![selec-filter](https://github.com/user-attachments/assets/c3bd6690-0743-4720-934b-4a407faec304)
And click the "selection operator" button, you can obtain the **union, intersection, difference, and symmetric difference** of two selection.
