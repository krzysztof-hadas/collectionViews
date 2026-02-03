# GaleriaZdjec

A native iOS photo gallery application built with Swift and UIKit. Browse through a collection of images in a grid layout and view them in full-screen with horizontal swipe navigation.

## Features

- **Grid Gallery View** - Images displayed in a responsive 2-column grid layout
- **Full-Screen Viewing** - Tap any thumbnail to view it full-size
- **Horizontal Paging** - Swipe left/right to browse through images sequentially
- **Smooth Animations** - Fade-in transitions when opening images

## Requirements

- Xcode 9.1 or later
- iOS 11.1+
- Swift 4.0

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd collectionViews
   ```

2. Open the project in Xcode:
   ```bash
   open GaleriaZdjec.xcodeproj
   ```

3. Select your target device or simulator and press `Cmd + R` to build and run.

## Project Structure

```
GaleriaZdjec/
├── AppDelegate.swift          # App lifecycle management
├── ViewController.swift       # Main gallery grid view controller
├── DrugiViewController.swift  # Full-screen image viewer
├── Komorka.swift              # Custom collection view cell
├── TablicaZdjec.swift         # Image data source array
├── Assets.xcassets/           # App icons and image assets
└── Base.lproj/
    ├── Main.storyboard        # Main UI layout
    └── LaunchScreen.storyboard
```

## Architecture

The app uses a straightforward UIKit architecture:

- **ViewController** - Implements `UICollectionViewDataSource`, `UICollectionViewDelegate`, and `UICollectionViewDelegateFlowLayout` to display images in a grid
- **DrugiViewController** - Uses `UIScrollView` with paging enabled for full-screen image browsing
- **Komorka** - Custom `UICollectionViewCell` subclass for displaying image thumbnails

## Device Support

- **iPhone** - Portrait orientation
- **iPad** - Portrait and landscape orientations

## Author

Krzysztof Hadas

## License

This project is available for educational and personal use.
