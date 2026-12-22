---
CreationDate: <% tp.date.now("YYYYMMDD") %>
UseBy:
Compound: ChangeMe
CAS: Optional
Concentration: ChangeMe
Solvent: ChangeMe
Location: Optional
Finished: false
---
<%* 
let d = tp.date.now("YYYYMMDD");
let label = "CHANGEME";
let index = 1;
let extension = ".md";
let name = d + "_" + label + ('00' + index).slice(-2);

function renameFile(newName) {
  let possibleLoc = "stocks-samples/" + newName + extension;
  return tp.file.exists(possibleLoc)
    .then((exists) => {
      if (exists) {
        index = index + 1;
        newName = d + "_" + label + ('00' + index).slice(-2);
        name = newName;
        return renameFile(newName);
      } else {
        return tp.file.rename(newName);
      }
    });
}

renameFile(name)
  .catch((error) => {
    console.error("Error:", error);
  });
%>
