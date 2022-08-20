
# .istat file format  
  
## Usage  
   
The main goal of this file structure is to store a world into a single file.  
  
## Global file structure  
  
<table style="text-align:center">  
<thead>  
  <tr>  
    <th>Name</th>  
    <th colspan="3">Byte</th>  
  </tr>  
</thead>  
<tbody>  
  <tr>  
    <td>map_type</td>  
    <td colspan="3">u1</td>  
  </tr>  
  <tr>  
    <td rowspan="3">minecraft_version</td>  
    <td rowspan="3">u3</td>  
    <td style="font-style:italic">major</td>  
    <td>u1</td>  
  </tr>  
  <tr>  
    <td style="font-style:italic">minor</td>  
    <td>u1</td>  
  </tr>  
  <tr>  
    <td style="font-style:italic">revision</td>  
    <td>u1</td>  
  </tr>  
  <tr>  
    <td>creation_date</td>  
    <td colspan="3">u8</td>  
  </tr>  
  <tr>  
    <td><a href="#Stats-structure">stats</a></td>  
    <td colspan="3">u?</td>  
  </tr>  
</tbody>  
</table>  
  
  
## Stats structure
