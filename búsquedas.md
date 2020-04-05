Resumen de las busquedas en el search component

<table>
  <tr>
   <td>Texto busqueda
   </td>
   <td>Queries
   </td>
  </tr>
  <tr>
   <td>papaya
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’ 
<p>
select *  from producto where name like ‘%papaya%’ 
   </td>
  </tr>
  <tr>
   <td>papaya, limón
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’  or name  like ‘%limón%’ 
<p>
select *  from producto where name like ‘%papaya%’  or name  like ‘%limón%’ 
   </td>
  </tr>
  <tr>
   <td>ing:papaya,limón
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’  or name  like ‘%limón%’ 
<p>
select *  from producto where name  like ‘%limón%’ 
   </td>
  </tr>
  <tr>
   <td>ing:(papaya,limón)
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’  or name  like ‘%limón%’ 
   </td>
  </tr>
  <tr>
   <td>papaya,ing:limón
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’  or name  like ‘%limón%’ 
<p>
select *  from producto where name  like ‘%papaya%’ 
   </td>
  </tr>
  <tr>
   <td>pro:papaya
   </td>
   <td>select *  from producto where name like ‘%papaya%’ 
   </td>
  </tr>
  <tr>
   <td>ing:papaya
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’ 
   </td>
  </tr>
  <tr>
   <td>ing:papaya,pro:limón
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’
<p>
select *  from producto where name  like ‘%limón%’ 
   </td>
  </tr>
  <tr>
   <td>ing:(papaya+limón)
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’  and name  like ‘%limón%’ 
   </td>
  </tr>
  <tr>
   <td>papaya+limón
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’  and name  like ‘%limón%’ 
<p>
select *  from producto where name like ‘%papaya%’  and name  like ‘%limón%’ 
   </td>
  </tr>
  <tr>
   <td>papaya+limón, pera
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’  and name  like ‘%limón%’  or name like ‘%pera%’
<p>
select *  from producto where name like ‘%papaya%’  and name  like ‘%limón%’  like name ‘%pera%’
   </td>
  </tr>
  <tr>
   <td>ing:papaya+limón
   </td>
   <td>select *  from ingrediente where name like ‘%papaya%’  and name  like ‘%limón%’ 
   </td>
  </tr>
  <tr>
   <td>ing:papaya+pro:limón
   </td>
   <td>error
   </td>
  </tr>
</table>
