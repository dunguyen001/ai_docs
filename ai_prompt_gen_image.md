# The Ultimate Guide to AI Image Generation Prompts

### For Midjourney, DALL-E 3, Stable Diffusion, FLUX.1 & More

This document provides a comprehensive guide to the art and science of crafting effective prompts for AI image generation models. Mastering this skill is the key to transforming your abstract ideas into stunning, high-quality visual art.

## Part I: The Golden Principles & Anatomy of a Perfect Prompt

A powerful prompt is not just a few descriptive words; it's a detailed set of instructions for the AI. Most models respond best when information is provided in a logical, structured manner.

### 1\. The Universal Prompt Template Structure

This is a foundational template you can adapt for almost any idea. While not every component is always necessary, following this order helps the AI interpret your request with greater accuracy.

```
[1. Image Type], [2. Subject Description], [3. Action/Pose], [4. Setting/Background], [5. Style & Medium], [6. Artist/Inspiration], [7. Technical Details], [8. Mood & Atmosphere]
```

**Component Breakdown:**

1.  **Image Type:** Define the final format.
      * `A photorealistic portrait`, `An oil painting`, `A 3D render`, `A logo design`, `A coloring book page`, `A cinematic film still`, `A concept art`.
2.  **Subject Description:** The "who" or "what." Be as specific as possible.
      * `a majestic lion with a golden mane`, `a futuristic female cyborg`, `an ancient, gnarled oak tree`, `a sleek, minimalist coffee machine`.
3.  **Action/Pose:** What is the subject doing?
      * `standing on a cliff edge`, `reading a glowing book`, `sprinting through a neon-lit city`, `contemplating the sunset`.
4.  **Setting/Background:** Where is the subject located?
      * `in an enchanted forest at midnight`, `on a bustling Tokyo street at night`, `inside a cozy, cluttered library`, `on the surface of Mars`.
5.  **Style & Medium:** What should the image look like?
      * `in the style of anime`, `impressionist painting`, `cyberpunk`, `steampunk`, `art deco`, `Ghibli-inspired`, `Pixar animation style`, `vintage photography`.
6.  **Artist/Inspiration:** Emulate a specific style.
      * `in the style of Van Gogh`, `by Hayao Miyazaki`, `inspired by Blade Runner`, `reminiscent of Annie Leibovitz's photography`.
7.  **Technical Details:** For fine-tuned control over the final image.
      * **Lighting:** `cinematic lighting`, `soft morning light`, `dramatic backlighting`, `neon glow`, `rim light`.
      * **Camera/View:** `wide-angle shot`, `close-up`, `macro shot`, `dutch angle`, `drone view`, `DSLR photography`, `shot on 85mm lens`, `f/1.8 aperture`.
      * **Color Palette:** `vibrant and saturated colors`, `monochromatic`, `pastel color scheme`, `warm tones`.
      * **Details:** `hyper-detailed`, `4K`, `8K`, `intricate details`, `sharp focus`.
8.  **Mood & Atmosphere:** The feeling the image should evoke.
      * `serene and peaceful`, `dark and mysterious`, `epic and awe-inspiring`, `whimsical and magical`, `nostalgic and emotional`.

### 2\. Template Application Example

**Idea:** A lonely astronaut on a strange planet.

**Applying the Template:**

```
// Prompt
A cinematic film still of a lone astronaut in a sleek white and orange spacesuit, standing on the edge of a crater, gazing at a swirling purple nebula in the sky. The setting is a desolate alien planet with glowing blue crystals dotting the landscape. Style is hyperrealistic sci-fi concept art, inspired by the visuals of the movie "Interstellar". Technical details include dramatic lighting from the nebula, a wide-angle shot to emphasize scale, and a deep, cosmic color palette. The mood is one of solitude, wonder, and epic discovery. 8K, highly detailed.
```

## Part II: Task-Specific Prompting Guide

### 1\. Text-to-Image

This is the most common function. Focus on rich descriptions and powerful keywords.

#### Text-to-Image Templates & Examples

**Character Template:**

```
[Image Type] of a [Age] [Gender/Creature] [Profession/Role], [Detailed description of appearance, clothing, and gear], [Pose/Action], [Background Setting], [Art Style], [Lighting/Mood], [Technical Details]
```

**Examples:**

```
// Prompt - Fantasy Knight
Concept art of an old, battle-hardened male knight, with a scarred face and a weary expression, wearing intricately detailed steel plate armor with golden engravings. He is kneeling, resting his hands on the hilt of his greatsword which is planted in the ground. Set in a ruined cathedral with sunbeams piercing through the broken ceiling. Style of a dark fantasy RPG, inspired by Frank Frazetta. Dramatic, solemn lighting. Hyper-detailed, trending on ArtStation.
```

```
// Prompt - Cyberpunk Girl
Photorealistic full-body portrait of a young Japanese woman, augmented with subtle cybernetic implants around her eyes. She is wearing a stylish, high-tech bomber jacket over a black dress, standing in a rain-slicked alleyway in Shinjuku, Tokyo. The background is filled with glowing neon signs creating a beautiful bokeh effect. Cinematic cyberpunk aesthetic, inspired by Blade Runner 2049. Moody, atmospheric, shot on a Sony A7III with an 85mm f/1.4 lens.
```

**Landscape Template:**

```
[Image Type] of a [Description of the landscape], featuring [Key elements and landmarks]. [Time of day/Weather conditions]. [Art Style], [Color Palette], [Mood], [Camera View]
```

**Example:**

```
// Prompt - Surreal Landscape
An epic digital painting of a surreal landscape where giant, glowing jellyfish float gracefully through a cloud-filled sky above a serene ocean. The water reflects the starlight from a starry night sky with two moons. Style of imaginative fantasy art, inspired by James Gurney. Bioluminescent, ethereal lighting. Vibrant pastel color palette. Peaceful and magical atmosphere. Ultra wide-angle view.
```

### 2\. Image-to-Image

This function uses a source image to influence composition, color, or style.

#### a. Style Transfer

Provide an image and describe the new style you want to apply to it.

**Template:**

```
https://www.wikihow.com/Source-an-Image [New Style Description]
```

**Or (with tools that support image uploads):**

```
// Prompt
Transform the image into an [Art Style]. A painting of a [Subject from image] in the style of [Artist/Movement].
```

**Examples (Assuming you upload a photo of a dog):**

```
// Prompt
An oil painting of the dog in the style of Vincent van Gogh's "Starry Night".
```

```
// Prompt
A 3D render of the dog in the style of a Pixar animated character, happy and energetic expression.
```

```
// Prompt
A Japanese Ukiyo-e woodblock print of the dog, set in a traditional Japanese garden.
```

#### b. Image Editing (Inpainting/Outpainting)

Provide an image, mask an area you want to change, and describe the desired change.

**Template (For tools with Inpainting):**

```
// [Select area to change] -> Prompt:
[The new object or modification you want]
```

**Example (For an image of a person holding a coffee cup):**

```
// [Select the coffee cup] -> Prompt:
a glowing magical potion in a crystal flask.
```

**Example (For an image of an empty room):**

```
// [Select the center of the room] -> Prompt:
a modern, comfortable gray sofa with yellow cushions.
```

**Example (For an image with a clear daytime sky):**

```
// [Select the sky] -> Prompt:
a dramatic sunset sky with orange and purple clouds.
```

## Part III: Curated Prompt Library by Theme

This is a collection of ready-to-use prompts, designed for inspiration and modification.

#### 1\. Portraits & Characters

```
// Photorealistic
A hyperrealistic, cinematic close-up portrait of a beautiful elderly woman with deep wrinkles and kind, sparkling blue eyes, natural window lighting, soft focus background, shot on Hasselblad X1D, 80mm lens, tack sharp details.

// Fantasy
Digital painting of a graceful wood elf archer, with long silver hair braided with flowers, wearing green leather armor, standing in a sun-dappled ancient forest, holding a glowing bow. Ethereal, magical atmosphere, style of Lord of the Rings concept art.

// Sci-Fi
Full-body concept art of a rugged male space marine in powered combat armor, holding a plasma rifle, standing on a metallic spaceship hangar deck, lens flares and smoke, gritty and realistic sci-fi style, inspired by Mass Effect.

// Anime
A dynamic anime key visual of a high school girl with vibrant pink hair, in a classic sailor uniform, mid-air as she jumps across city rooftops at sunset, Tokyo skyline in the background, style of Makoto Shinkai, vibrant colors, emotional.

// Historical
A dignified oil painting portrait of a 17th-century Dutch merchant in his study, surrounded by books and maps, wearing a dark velvet coat with a lace collar. Rembrandt-style lighting (chiaroscuro), rich textures, solemn mood.
```

#### 2\. Landscapes & Environments

```
// Epic Fantasy
An epic, ultra-wide digital painting of a colossal, moss-covered stone titan sleeping amongst a mountain range, waterfalls cascading down its body, tiny adventurers standing at its feet for scale. Lord of the Rings aesthetic, awe-inspiring, matte painting.

// Cozy & Peaceful
A cozy, isometric 3D render of a small witch's potion shop, cluttered with glowing bottles, bubbling cauldrons, and ancient books. Warm, inviting candlelight, whimsical and magical style, like a scene from a fantasy game.

// Dystopian
A cinematic photo of a dystopian cyberpunk city street after a heavy rain, reflections of neon signs on the wet asphalt, flying vehicles whizzing by overhead. Moody, dark, atmospheric, Blade Runner aesthetic, 8K.

// Surreal Nature
A surreal landscape where the ground is a giant chessboard and the trees are made of crystal, a river of liquid starlight flows through it. Dreamlike, imaginative, inspired by Salvador Dali.

// Underwater World
A vibrant, highly detailed underwater photograph of a bustling coral reef city built by a civilization of merfolk, bioluminescent structures and fantastical sea creatures swimming by. National Geographic style, cinematic lighting.
```

#### 3\. Objects & Product Shots

```
// Futuristic Gadget
Sleek, professional product shot of a futuristic holographic communication device, floating mid-air against a clean, minimalist dark background. Studio lighting, soft blue glow, sharp focus, 8K, commercial photography style.

// Ancient Artifact
A dramatic photo of a mysterious, ancient golden amulet with glowing runes, resting on a stone altar in a dark, forgotten temple. Single spotlight from above, god rays, Indiana Jones mood, hyper-detailed.

// Food Photography
A mouth-watering, professional food photograph of a stack of fluffy pancakes, drizzled with maple syrup, topped with fresh berries and a pat of melting butter. Soft morning light, shallow depth of field, vibrant colors.

// Vehicle Design
Dynamic concept design of a futuristic, electric sports car with aggressive aerodynamics and glowing light strips, racing on a winding mountain road at dusk. Motion blur, cinematic shot, sleek and modern.
```

#### 4\. Abstract & Conceptual

```
// Emotions
Abstract art representing the feeling of 'serendipity', using swirling shapes, unexpected color combinations of pastel pink and electric blue, and glowing light trails. Fluid, dynamic, and joyful.

// Concepts
A symbolic image representing 'the flow of time', depicted as a clock face dissolving into a river of sand and stars, flowing through an hourglass. Conceptual, thought-provoking, surrealism.

// Textures
A macro photograph of iridescent soap bubble film, showing a universe of swirling rainbow colors and patterns. Abstract, beautiful, intricate details.
```

## Part IV: Tips for Specific AI Platforms

While the core principles are universal, each model has its own "personality."

  * **Midjourney:**

      * **Excels at:** Artistic styles, creative interpretation, and atmosphere.
      * **Tips:** Use evocative, poetic language. Midjourney is excellent at blending abstract concepts.
      * **Useful Parameters:**
          * `--ar 16:9` (Sets the aspect ratio)
          * `--s 250` (Stylize value from 0-1000 for more artistic freedom)
          * `--c 50` (Chaos value from 0-100 for more varied results)
          * `--no text, words, watermark` (A negative prompt to exclude unwanted elements)

  * **DALL-E 3 (via ChatGPT/Copilot):**

      * **Excels at:** Understanding natural language, adhering to complex details, and generating text within images.
      * **Tips:** Write prompts as if you're describing the image to a person. You can use long, complete sentences. For example: "Show me a scene where..."

  * **Stable Diffusion:**

      * **Excels at:** Deep customization, a vast community with specialized models (checkpoints, LoRAs), and a high degree of user control.
      * **Tips:** Often works best with individual keywords and phrases separated by commas. Using a "negative prompt" is almost essential for high-quality results.
      * **Example Prompt:** `masterpiece, best quality, 1girl, solo, brown hair, blue eyes, school uniform, standing in a classroom, sunlight, (detailed face:1.2)`
      * **Example Negative Prompt:** `(worst quality, low quality:1.4), bad hands, deformed, blurry, ugly, text, watermark`

  * **FLUX.1 / Imagen:**

      * **Excels at:** Extreme photorealism and accurately following long, complex prompts.
      * **Tips:** Similar to DALL-E 3, these models are designed to understand natural language. Provide as much detail as possible, describing the scene meticulously, and the AI will attempt to render it with high fidelity.
