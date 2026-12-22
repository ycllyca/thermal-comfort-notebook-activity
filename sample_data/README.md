# Sample data

This folder contains a minimal dataset for running the demonstration and assessment notebooks outside the original course environment.

| Path | Content |
| --- | --- |
| `hobodata/` | Six sensor CSV files, one per logger, recorded in the lecture theatre used for the activity. Each file is an excerpt of the logger export covering 20 August 2024, 09:00:00 to 14:30:00 (10-second readings), which includes the time windows in the demonstration input table and in all five group-specific input tables. Columns and format are unchanged. |
| `E2_Lec.png` | Floor plan of the lecture theatre, used as the heatmap background in Task 2 |
| `img/sitting.jpg` | Seated occupant image for Task 3 |
| `img/standing.jpg` | Standing occupant image for Task 3 |
| `img/winter_clothing.jpg` | Clothing image for Task 4 |

## Using the sample data

1. Copy this `sample_data` folder to your Google Drive, for example to `MyDrive/sample_data`.
2. In the notebook, replace the shared-drive paths with the paths to this folder:

```python
folder_path    = "/content/drive/MyDrive/sample_data/hobodata"   # Task 1 (first code cell)
floorplan_path = "/content/drive/MyDrive/sample_data/E2_Lec.png" # Task 2
# Task 3: replace 'img/xxx' in the two cv2.imread(...) calls with
#   /content/drive/MyDrive/sample_data/img/sitting.jpg
#   /content/drive/MyDrive/sample_data/img/standing.jpg
```

3. Use the parameters in `CA3-P2_Demo_Table_1.pdf` or `CA3-P2_Table_1_Groups_A-E.pdf` for the time window, sensor ID and timestamp. The sensor coordinates in Task 2 already match these six loggers.

The occupant images are not the images used in class, so the Task 3 and Task 4 outputs will differ from those described in the worksheet and shown in `Example_Material.ipynb`. Task 4 is not fully covered by the sample data. The assessment notebook only displays two pre-generated clothing-detection images (`dress1.png`, `dress2.png`), which are not included, so instructors need to supply their own detection images. The demonstration notebook runs clothing detection on one image, for which `img/winter_clothing.jpg` can be used (replace `typical_winter_clothing.png` in the image path), but this requires a Roboflow API key (the `api_url` and `api_key` fields are blank in the repository).

## Sources and licences

The sensor data and the floor plan are released under the repository licence (CC BY 4.0).

The occupant images are used under the [Unsplash License](https://unsplash.com/license) and are not covered by the repository's CC BY 4.0 licence. They were downscaled to a maximum of 1600 px.

| File | Photographer | Source |
| --- | --- | --- |
| `img/sitting.jpg` | Marionel Luciano | https://unsplash.com/photos/woman-in-black-and-yellow-floral-dress-sitting-on-white-wooden-fence-during-daytime-cCKmXQT_lvI |
| `img/standing.jpg` | Tam Nguyen | https://unsplash.com/photos/selective-focus-of-woman-wearing-red-long-sleeved-shirt-and-blue-denim-skirt-standing-on-road-ucmVImW1coE |
| `img/winter_clothing.jpg` | Toni Hukkanen | https://unsplash.com/photos/woman-wearing-black-jacket-sVuKNrh4zOo |
