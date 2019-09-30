# Overview

HexManiacAdvance (intenally known as just HexManiac) is designed as three main parts.

* HexManiac.Core: Contains the meat of the logic.
* HexManiac.Tests: Contains 500+ automated tests, validating that all the features work as expected.
* HexManiac.WPF: Contains all the UI elements, controlling how everything is displayed.

The application is built using the Model-View-ViewModel design pattern. All the View pieces are contained within HexManiac.WPF, while all the ViewModel and Model parts are stored in HexManiac.Core.

# The Model
Primary class to look at: src/HexManiac.Core/Models/PokemonModel.cs

The model for a single file is broken between two categories of types. Runs, which represent ranges of related data: and DataFormats, which represent the metadata for a single byte. All the runs for a file exist all the time, but DataFormats are added and removed on the fly based on what the user is doing.

## Runs

Once a file is loaded into a byte array, the main purpose of the model is to add meta data, making it possible to understand the *purpose* behind different sections of the file. To this end, the model primarily stores an ordered list of 'runs' (see `IFormattedRun`) which obey the following rules:

* A run has a start point and a length.
* Runs cannot overlap.
* Runs know about locations that point to them.
* Runs know how to create a "data format" (see `IDataFormat`) that describes a single byte within the run.

In general, this system is fairly lightweight and flexible, allowing a run to describe a large number of different things within the file. For example, `PCSRun` describes a stream of bytes that represents text within the game. The run contains some utility methods for working with that data, but the entire data structure is only 16 bytes larger than a default object.

## DataFormats

As mentioned, each run knows how to create a 'data format' (see `IDataFormat`) for a specific byte. This smaller model object contains only a single method by default: `Visit`. `IDataFormat` uses the visitor design pattern. As a downside, this means that `IDataFormat` and `IDataFormatVisitor` need to be aware of all implementations of `IDataFormat`. As an upside, this means that `IDataFormat` need not be aware of *any* operations that can be performed differently depending on which data format is in use. Some examples include:

* Working with Cut/Copy/Paste/Delete.
* Working with keyboard edits.
* Bringing up different context menus when the user right-clicks.
* Drawing a cell in the user interface containing the formatted byte.

Thanks to the visitor pattern, each of these operations need to know about every possible DataFormat, but none of them need to know about each other.

# The ViewModel
Primary class to look at: src/HexManiac.Core/ViewModels/ViewPort.cs

While the model mostly deals with an entire file, the ViewModel deals with only the part of a file that a user can see at a given time: a 'view port'. Within a single tab, the ViewPort is the most important ViewModel object, supported by the ToolTray. The tabs are collected together into the `EditorViewModel`, which represents the overall editor wrapped around the tabs, containing extra features like undo/redo, open new file, and save all.

## ViewPort helpers: ScrollRegion and Selection

The basic feature of the ViewPort is to provide an area (width, height, and data offset) in which to present data. This general "what am I showing" behavior is handled by the ScrollRegion.

Beyond that, the ViewPort needs to handle the cursor and data selection. The keyboard and mouse commands for this live in the Selection helper class.

Next, the ViewPort is in change of editing. The ViewPort handles editing directly, although many operations are offloaded to visitors for the different data formats, since editing often depends on the data format.

# The View

## MainWindow

## TabView

## HexContent

## FormatDrawer

