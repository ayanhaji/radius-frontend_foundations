# Task 3: Tables, Media, and Embedded Content

## 1. HTML Table

I used an HTML table to display the weekly learning schedule of Future Coders Network.

The table contains three columns: Day, Activity, and Description. It uses the `<caption>` element to describe the table, `<thead>` to group the column headings, and `<tbody>` to group the activity rows.

I used `scope="col"` for column headings and `scope="row"` for the day headings to help browsers and assistive technologies understand the relationship between the headings and the table data.

The table contains five learning activities scheduled throughout the week.

## 2. Figures and Captions

I used the `<figure>` element to group images with their descriptions.

Each figure contains an `<img>` element with meaningful alternative text (`alt`) and a `<figcaption>` element to provide a visible description of the image.

The first image represents a software development workspace, while the second illustrates artificial intelligence and robotics.

## 3. Audio and Video

I used the `<audio>` and `<video>` elements to add multimedia content to the learning schedule page.

Both elements include the `controls` attribute, allowing users to play, pause, and control the media.

I used the `<source>` element with the appropriate MIME types:
- `audio/mpeg` for the MP3 audio file.
- `video/mp4` for the MP4 video file.

I also included fallback download links inside the media elements so users can download the files if their browsers cannot play them.

The audio and video files are stored in the local `media` folder. Both files are smaller than 5 MB. I did not use autoplay, so users can choose when to play the media.

## 4. Embedded Content

I used the `<iframe>` element to embed an external YouTube learning video about HTML and CSS.

I added a descriptive `title` attribute to help people using assistive technologies understand the content of the embedded frame.

I also used the `width` and `height` attributes to define the dimensions of the embedded video.

## 5. Blockquote and Code Example

I used the `<blockquote>` element to display a quotation related to web accessibility. The `cite` attribute identifies the source of the quotation.

I used the `<pre>` and `<code>` elements to display an HTML code example. The `<pre>` element preserves whitespace and formatting, while `<code>` identifies the content as computer code.

## 6. Media Credits

### Audio
- **File:** `network-introduction.mp3`
- **Title:** Technology Logo
- **Creator:** 35433346
- **Source:** [Pixabay – Technology Logo](https://pixabay.com/sound-effects/musical-technology-logo-154000/)
- **Licence:** [Pixabay Content License](https://pixabay.com/service/license-summary/)

### Video
- **File:** `coding-workshop.mp4`
- **Title:** Experienced programmer working on a powerful computer
- **Source:** [Mixkit – Experienced Programmer](https://mixkit.co/free-stock-video/experienced-programmer-working-on-a-powerful-computer-41656/)
- **Licence:** See the licence displayed on the Mixkit clip page.