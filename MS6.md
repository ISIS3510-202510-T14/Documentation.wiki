# Value Proposition
Campus Picks transforms the university sports experience by integrating a centralized event calendar, a virtual betting system based on non-monetary Campus Coins, and interactive social features into a single platform. Unlike existing solutions that rely on fragmented notifications or generic social media updates—and unlike apps such as BetNow, which focus on real-money betting and expose users to financial risk—Campus Picks consolidates all relevant information, making it easier for students to follow games and engage with campus sports in a safe, risk-free environment.

# Table Of Contents
 - [1. Colour Palette and Its Rationale](#1-colour-palette-and-its-rationale)
   - [1.1. Colour Palette](#11-colour-palette)
   - [1.2. Rationale for the Selected Color Palette](#12-rationale-for-the-selected-color-palette)
 - [2. Fonts](#2-fonts)
 - [3. Icons and images](#3-icons-and-images)
 - [4. UI prototype](#4-ui-prototype)
   - [4.1. Start](#41-start)
   - [4.2. Sign In](#42-sign-in)
   - [4.3. Sign Up](#43-sign-up)
   - [4.4. Forgot Password](#44-forgot-password)
   - [4.5. Reset Password](#45-reset-password)
   - [4.6. Create an Account](#46-create-an-account)
   - [4.7. Prediction Upcoming](#47-prediction-upcoming)
   - [4.8. Prediction Upcoming Favorite](#48-prediction-upcoming-favorite)
   - [4.9. Prediction Finished](#49-prediction-finished)
   - [4.10. Match Info](#410-match-info)
   - [4.11. Bet Amount](#411-bet-amount)
   - [4.12. Bet Succesful](#412-bet-succesful)
   - [4.13. Market Place](#413-market-place)
 - [5. Navigational Patterns](#5-navigational-patterns)


# 1. Colour Palette and Its Rationale

## 1.1. Colour Palette

![PaletaColores](https://github.com/user-attachments/assets/38749292-dda7-4c1e-884b-5479af6abc8a)


## 1.2. Rationale for the Selected Color Palette
### 1. *Use of HSL (Hue, Saturation, Lightness)*  
- *Human-friendly:*  
  The palette is defined entirely using the HSL color space, offering intuitive control over color choices. HSL allows direct manipulation of colors based on human perception rather than opaque hex or RGB values, making it easier to create coherent and visually pleasing schemes.

- *Practical Adjustments:*  
  By working with hue, saturation, and lightness independently, the palette achieves subtle adjustments without unintentionally shifting to undesired colors.


---

### 2. *Greyscale (Warm-Neutral Greys)*  
- *Not Pure Grey:*  
  The chosen greys (hue: 30°, saturation: ~6%) align with the concept that "greys don’t have to be grey." Rather than neutral (0% saturation) greys, these slightly warm greys give the interface a subtly inviting feel, preventing it from feeling cold or sterile—ideal for extended dark-mode usage.

- *Comprehensive Shades:*  
  Nine distinct shades (from darkest grey900 at 8% lightness up to grey100 at 95%) provide flexibility for creating clear hierarchies, depth, and layering without relying on opacity or dynamic color functions.

- *Accessibility:*  
  The broad range ensures strong contrast for readability (e.g., grey900 as text on grey100 backgrounds meets or exceeds WCAG guidelines).

---

### 3. *Purple as Primary (Vibrant yet Balanced)*  
- *Intentional Hue (around 270°):*  
  Purple conveys creativity and fun, aligning perfectly with the desired "fun" personality. The base purple (purple500: hue 270°, saturation 80%, lightness 50%) is vivid enough to function well as a primary color for CTAs and brand elements without overpowering users in a dark-mode context.

- *Perceptual Brightness Adjustments:*  
  Darker shades (purple900, purple800) slightly shift hue towards cooler blue (264–265°), consistent with theory recommendations about adjusting hues for perceived brightness. This prevents darker purples from appearing muddy or dull.

- *Preserved Saturation at Lightness Extremes:*  
  Lighter shades (purple100, purple200) maintain or slightly enhance saturation to avoid washed-out appearances. This ensures they remain visually vibrant even at higher lightness values.

---

### 4. *Accent Colors (Error, Success, Warning)*  
- *Clear Visual Semantics:*  
  Accent colors follow clearly defined semantic roles:
  
  - *Error (Red, hue ~0°):*  
    Chosen for intuitive recognition of negative states. Variations (errorLight, error, errorDark) provide enough flexibility for interactive feedback (e.g., hover, active states).
  
  - *Success (Teal, hue ~180°):*  
    Teal is selected instead of pure green because it feels fresh and vibrant, providing good contrast in dark mode without clashing against purple or grey shades.
  
  - *Warning (Orange-Yellow, hue ~46–50°):*  
    Slightly shifted away from pure yellow (60°) to improve readability and prevent overly bright or distracting appearances.

- *Accessibility and Usability:*  
  Each accent category offers multiple shades to meet accessibility contrast ratios without compromising aesthetic quality, aligning with the theory’s notion that "accessible doesn’t have to mean ugly."

- *Multiple Channels for Communication:*  
  By defining clear semantic roles and shades, the design ensures visual communication doesn't rely solely on color, respecting colorblind users and accessibility guidelines.

---

### 5. *Dark Theme Orientation*  
- *Contrast and Readability:*  
  The overall palette was explicitly designed for a dark background (grey900). Each color is tested for readability and appropriate contrast, ensuring compliance with accessibility standards (WCAG guidelines).

- *Depth and Hierarchy:*  
  The clearly defined steps in grey and purple scales facilitate visual hierarchy, essential for complex UIs. The darkest shades are ideal for backgrounds, medium shades for layers and cards, and the brightest shades for highlights and interactive elements.

- *Fun yet Comfortable:*  
  The combination of warm greys and vibrant purples results in a dark theme that feels engaging and enjoyable ("fun") rather than stark or overly professional, perfectly matching the specified brand personality.

---

[Back to Table of Contents](#table-of-contents)  

# 2. Fonts

![Imagen de WhatsApp 2025-02-28 a las 19 22 06_8cf00869](https://github.com/user-attachments/assets/a466e25a-5ed4-4760-b721-f906a0742f01)

[Back to Table of Contents](#table-of-contents)  

# 3. Icons and images

**Some Icons:**

![SomeIcons](https://github.com/user-attachments/assets/151870cc-fc81-4347-bfa3-be4d21a4ec62)

---
When it comes to handling images and icons within our application, we decide to follow a comprehensive and careful approach, prioritizing visual clarity, design consistency, and compliance with copyright guidelines.

Firstly, *we exclusively utilize high-quality, royalty-free images* sourced from trusted platforms like *Unsplash*, ensuring each photograph complements the design without legal concerns. We avoid placeholder images and instead carefully select or commission content tailored specifically to our application's aesthetic and functional requirements.

To guarantee *text readability over images*, we proactively address contrast issues. Since images often feature a wide range of brightness and color variations, we strategically apply semi-transparent overlays, typically dark overlays for lighter images or lighter overlays for darker backgrounds. This approach tones down visual complexity and ensures text stands out clearly. Additionally, we apply subtle, glow-like text shadows around text elements, enhancing legibility without sacrificing the image’s vibrancy.

Regarding *icons, our strategy prioritizes visual quality, scalability, and uniqueness. **We generate many icons using AI tools* to produce original, custom graphics free from copyright constraints. Moreover, we choose scalable file formats such as SVG, EPS, or PDF whenever possible. These formats allow icons to scale smoothly at various sizes without losing clarity or becoming pixelated, crucial for maintaining professional and sharp visuals across different screen sizes.

We strictly respect the intended sizes of both images and icons. Bitmap images, including photographs and screenshots, are never scaled beyond their original dimensions to avoid quality degradation. When needing larger icons, instead of scaling small assets (like standard 24px icons) to bigger sizes, we place the original-sized icon within visually appealing containers or use higher-resolution, specifically designed graphics. Conversely, we also avoid scaling down large graphics excessively, particularly screenshots, which can render important details or text illegible. Instead, we present partial screenshots or capture images specifically optimized for smaller layouts.

Finally, handling *user-uploaded content* presents unique challenges since we have limited control over the image quality, aspect ratio, or colors. To address these concerns, we constrain user images within fixed-size containers using techniques such as cropping (BoxFit.cover). This ensures consistent presentation without layout disruption. To further enhance visual clarity, especially when image backgrounds blend into our app’s UI, we employ subtle inner shadows or semi-transparent inner borders around the image container, providing definition without clashing colors or overly harsh borders. In some cases, a semi-transparent overlay is added to unify and harmonize the visual tone.

Overall, this comprehensive strategy, clearly demonstrated through our Flutter widgets and styling approaches, ensures images and icons within our application consistently support usability, visual appeal, and a polished user experience.

[Back to Table of Contents](#table-of-contents)  

# 4. UI prototype

## 4.1. Start 

![Start](https://github.com/user-attachments/assets/52f29ee4-aa46-4863-b792-7a890ca16d6a)
[Back to Table of Contents](#table-of-contents)  

## 4.2. Sign In

![05_Sign_In](https://github.com/user-attachments/assets/79b84c6f-0684-45e3-8d4e-eb60279fbce4)
[Back to Table of Contents](#table-of-contents)  

## 4.3. Sign Up
![06_Sign_Up](https://github.com/user-attachments/assets/fd6ab39f-66ba-4707-bec6-9c326d0dc582)
[Back to Table of Contents](#table-of-contents)  

## 4.4. Forgot Password
![08_Forgot_Password](https://github.com/user-attachments/assets/2fed10bc-62a5-4180-aa28-62cf3b6f5060)
[Back to Table of Contents](#table-of-contents)  

## 4.5. Reset Password
![09_Reset_Password](https://github.com/user-attachments/assets/826ed895-79f9-4717-8e4a-ede66ab8ddb0)
[Back to Table of Contents](#table-of-contents)  

## 4.6. Create an Account
![10_Create An Account](https://github.com/user-attachments/assets/e10c7370-f326-40df-ba19-ccb22833d4b0)
[Back to Table of Contents](#table-of-contents)  

## 4.7. Prediction Upcoming
![16_Prediction_upcoming](https://github.com/user-attachments/assets/d20b7e2b-d909-4d50-8799-948ded8bea56)
[Back to Table of Contents](#table-of-contents)  

## 4.8. Prediction Upcoming Favorite
![16_Prediction_upcoming_favorite](https://github.com/user-attachments/assets/c25035e1-f897-4e14-a7fb-834538788856)
[Back to Table of Contents](#table-of-contents)  

## 4.9. Prediction Finished
![17_Prediction_finished](https://github.com/user-attachments/assets/3c0d6104-3793-4a91-959e-99f4032366b3)
[Back to Table of Contents](#table-of-contents)  

## 4.10. Match Info
![Match Info](https://github.com/user-attachments/assets/016d89ef-9b1a-40dc-82c4-67f0ed6e22b9)
[Back to Table of Contents](#table-of-contents)  

## 4.11. Bet Amount
![33_Bet_Amount](https://github.com/user-attachments/assets/1befbf5c-766f-4789-b2e0-013fdeeda97c)
[Back to Table of Contents](#table-of-contents)  

## 4.12. Bet Succesful
![35_Bet_Succesful](https://github.com/user-attachments/assets/ddaf1a59-bc77-4ec3-854d-88effaa529b9)
[Back to Table of Contents](#table-of-contents)  

## 4.13. Market Place

![41_Market_Card](https://github.com/user-attachments/assets/ca0b95d8-8bd2-4d46-9e66-9638b8c4c45c)
[Back to Table of Contents](#table-of-contents)  

# 5. Navigational Patterns

Below is a more detailed outline of how users flow through the app, highlighting each screen’s purpose and the transitions between them. This structure ensures a clear, user-friendly experience:

1. **Splash Screen**  
   - **Purpose**: The initial welcome screen that showcases the app’s branding and sets the tone for the user experience.  
   - **Next Step**: Users can proceed to either **Sign In** or **Sign Up**.

2. **Sign In**  
   - **Purpose**: Returning users enter their credentials.  
   - **Paths**:  
     - **Successful Login** → Redirects to **Prediction Upcoming**.  
     - **Forgot Password** → Takes users to the **Forgot Password** screen.

3. **Forgot Password**  
   - **Purpose**: Helps users recover or reset their credentials if they can’t log in.  
   - **Next Step**:  
     - **Reset Password** → After confirmation, user can return to **Sign In**.

4. **Sign Up**  
   - **Purpose**: New users create an account by providing basic details.  
   - **Next Step**:  
     - **Create an Account** → Once completed, user is taken to **Prediction Upcoming**.

5. **Create an Account**  
   - **Purpose**: Completes the registration process, ensuring the user’s profile is set up.  
   - **Next Step**:  
     - **Prediction Upcoming** → The user is now ready to explore predictions.

6. **Prediction Upcoming**  
   - **Purpose**: Central hub for viewing upcoming predictions or matches. This is the primary home screen for frequent users.  
   - **Paths**:  
     - **Bet Amount** → If the user chooses a specific match to bet on.  
     - **Prediction Finished** → Shows concluded events or matches.  
     - **Prediction Favorite** → Displays the user’s favorited predictions.  
     - **Market Place** → Offers a broader range of betting opportunities or markets.  
     - **Match Info** → Provides detailed information about a selected match or event.

7. **Match Info**  
   - **Purpose**: Presents in-depth details of a specific match, including teams, stats, and other relevant data.  
   - **Next Step**:  
     - **Bet Amount** → The user can place a wager on the match.

8. **Bet Amount**  
   - **Purpose**: Allows the user to select and confirm their wager.  
   - **Next Step**:  
     - **Bet Successful** → Confirms that the user’s bet has been placed successfully.

9. **Bet Successful**  
   - **Purpose**: Provides feedback on a successful bet.  
   - **Next Step**:  
     - **Return to Prediction Upcoming**.

[Back to Table of Contents](#table-of-contents)  

---

