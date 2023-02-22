# Setup
- Install [Node.js](https://nodejs.org/en/)
- Run `npm install` in /frontend directory

# Usage

Beside giving the output in `./output`, our GUI is an all-in-one platform that is used to monitor all outputs in a React DOM. The GUI automatically pops up in your browser once running the tool via `--all` detect option. Alternatively, you can view the current results in the output folder without re-running the tool using `--frontend` detect option.

![Screen Shot 2023-02-22 at 10 58 58 am](https://user-images.githubusercontent.com/68264720/220518334-02b67e22-3cb3-4999-806f-cdf5fc3d5bb7.png)


The graph will be live updating while the detection is running in the background.

The force graph displays all screenshots taken by the tool. Screenshots are grouped and colour coded by activity. 

The arrows between screenshots shows the path taken between screens. The entry icon at the top left of some screenshots indicates the beginning of a path. Screenshots can be dragged and moved around the force graph if the links become confusing. 

Clicking on a screenshot will display its results on the right panel. The screenshot currently being viewed will have an eye icon, and all screenshots belonging to the same activity will be highlighted yellow. 