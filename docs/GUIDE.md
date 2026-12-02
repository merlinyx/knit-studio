# Using Knit Studio

Short steps for turning a drawing into knitting-machine files.

**Before you start:** draw your shape in black on a white background and save
it as a PNG or JPG.

- **Spacer panel:** the panel's shape, either filled in or as a closed outline.
- **Tube:** a side view of the whole tube, filled in.

## Make a spacer panel

1. Click **Spacer panel** at the top.

   ![The Spacer panel tab selected](images/spacer-1-tab.png)

2. Drag your drawing into the **Pattern image** box, or click **choose a file**.
   Closed outlines are filled in automatically.

   ![A drawing in the Pattern image box](images/spacer-2-image.png)

3. Under **Image**, enter the **Finished width** and **Finished height** in inches.

   ![Finished width and height](images/spacer-3-size.png)

4. Under **Yarns**, choose a carrier for **Front face**, **Back face** and
   **Filler**. To knit two yarns together, tick **Plate** and choose the second
   carrier.

   ![Yarn carriers, with Plate ticked](images/spacer-4-yarns.png)

5. Check the preview on the right. The panel should be a solid shape. If only
   the outline appears, your drawing has a gap: close it and drop the image in
   again.

   ![The stitch preview](images/spacer-5-preview.png)

6. Type a **Design name**, choose where to **Save files to**, and click
   **Generate files**.

   ![Generate files and the list of saved files](images/spacer-6-generate.png)

7. Click **Open folder**. The `.dat` file is the one for the knitting machine.

## Make a tube

1. Click **Tube** at the top.
2. Drag the tube's side profile into the **Pattern image** box.
3. Under **Image**, enter the **Widest diameter** and **Height** in inches.
4. Under **Yarns**, choose the **Main yarn**.
5. *Optional:* to knit part of the tube in another yarn, click
   **+ Add section** under **Sections**. Enter its courses (course 1 is the
   bottom) and choose its yarn. Tick **Plate** to use two yarns.

   ![A section with plated yarn](images/tube-1-sections.png)

6. *Optional:* to close the top with a flap, set **Finish** to
   **Flap joined across the top**.

   ![Finish set to a flap](images/tube-2-finish.png)

7. Check the preview, then type a **Design name** and click **Generate files**.

   ![The tube preview](images/tube-3-preview.png)

## If you see a red message

The design can't be knitted with the current settings, so **Generate files**
stays greyed out. The message names the setting to change. For example, a tube
whose width changes too quickly needs a larger **Height**.

![A red message above the preview](images/error-message.png)

## More things you can do

- **Presets:** choose a saved machine setup from **Preset** at the top, or
  click **Save as preset…** to keep your current yarns and gauges.
- **Reopen a design:** click **Open settings…** and choose the design's
  `-recipe.json` file.
- **Stitch charts:** set **What the image means** to **Exact stitch chart**.
  Each pixel is then one stitch, and you don't enter a size.
- **More options:** tick **Show advanced settings** at the bottom of the left
  panel.
- **Getting help:** send the design's `-recipe.json` file. It contains the
  image and every setting. The app's log is in
  `~/Library/Application Support/Knit Studio/` on a Mac and
  `%APPDATA%\Knit Studio\` on Windows.
