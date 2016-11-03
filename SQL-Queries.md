##Quick Introduction

**SQL** is a standard language for accessing databases. We use SQL [queries](https://github.com/namibmap/IPPR/wiki/Glossary/#queries) to retrieve information that we have stored previously in our databases ([download databases here](https://github.com/namibmap/IPPR/wiki/Download-Databases)). Although SQL format and syntax seems complicated, it is pretty easy to understand once you have a basic grasp of what is going on. A tutorial can be found [here](http://www.w3schools.com/sql/) and a good cheat sheet [here](http://www.cheat-sheets.org/sites/sql.su/). 
  

The keywords used in the examples below:  
 
[SELECT ... FROM](http://www.tutorialspoint.com/sql/sql-select-query.htm) &nbsp;|&nbsp; [LEFT JOIN ... ON](http://www.tutorialspoint.com/sql/sql-left-joins.htm) &nbsp; | &nbsp; [WHERE](http://www.w3schools.com/sql/sql_where.asp) &nbsp; | &nbsp; [NULL](http://www.w3schools.com/sql/sql_null_values.asp) &nbsp;|&nbsp; [INNER JOIN ... ON](http://www.w3schools.com/sql/sql_join_inner.asp) &nbsp;|&nbsp; [ORDER BY ... ASC/DESC](http://www.w3schools.com/sql/sql_orderby.asp) &nbsp;|&nbsp; [AND](http://www.w3schools.com/sql/sql_and_or.asp)
##Examples


An unpacking of each company involved in a [PEL](https://github.com/namibmap/IPPR/wiki/Glossary#pel) either as an license holder, operator, or minority interest. This would include details on
company headquarters, [principals](https://github.com/namibmap/IPPR/wiki/Glossary#company-principals), shareholders/directors, links to further information.

<i>
**SELECT** * **FROM** license_holdings  
**LEFT JOIN** licenses **ON** (license_holdings.license_holding_license_id = licenses.license_id)  
**LEFT JOIN** companies **ON** (license_holdings.license_holding_company_id = companies.company_id)   
	**WHERE** license_holdings.license_holding_end_date IS NULL; 
</i>

<i>
**SELECT** * **FROM** operators  
**LEFT JOIN** licenses **ON** (operators.operator_license_id = licenses.license_id)  
**LEFT JOIN** companies **ON** (operators.operator_company_id = companies.company_id)  
	**WHERE** operators.operator_end_date **IS NULL**;
</i>

<i>
**SELECT** * **FROM** roles  
**LEFT JOIN** people **ON** (people.person_id = roles.role_person_id)  
**LEFT JOIN** companies **ON** (roles.role_company_id = companies.company_id);  
</i>

--
Some means of making cross links i.e. when a name is linked to two or more companies or has been linked to other companies in the past

<i>
**SELECT** l.*, people.* **FROM** roles l  
**INNER JOIN** roles r **ON** (l.role_company_id != r.role_company_id **AND** l.role_person_id = r.role_person_id)  
**LEFT JOIN** people **ON** (l.role_person_id = people.person_id)  
</i>

--
Information on historic changes of ownership among these companies
(going back to 2008 at least) in terms of people but also shareholdings
(percentages). Information should be viewable/accessible from various
starting points i.e.. [PEL](https://github.com/namibmap/IPPR/wiki/Glossary#pel), licence block, company, individual, Namibian or foreign etc.

<i>
**SELECT** * **FROM** company_holdings;
</i>
--
Number of licenses in which NAMCOR has a share

<i>
**SELECT** * **FROM** licenses  
**INNER JOIN** license_holdings **ON** (license_holdings.license_holding_license_id = licenses.license_id)  
**WHERE** license_holdings.license_holding_company_id = 42;  
</i>

--
Most transparent [PELs](https://github.com/namibmap/IPPR/wiki/Glossary#pel) (i.e where public info is available).

<i>
**SELECT** * **FROM** companies  
**LEFT JOIN** jurisdictions **ON** (companies.company_jurisdiction_id = jurisdictions.jurisdiction_id)  
**LEFT JOIN** tax_havens **ON** (jurisdictions.jurisdiction_tax_haven_id = tax_havens.tax_haven_id)  
**ORDER BY** companies.company_untraceable ASC, tax_havens.tax_haven_secrecy_score **ASC**  
</i>

--
Most secretive (Namibian companies that can't be traced at the
[Registrar of Companies](https://github.com/namibmap/IPPR/wiki/Glossary#registrar-of-companies) here and those international ones based in [offshore tax havens](https://github.com/namibmap/IPPR/wiki/Glossary#offshore-tax-havens) like the Bermudas, Virgin Islands etc)

<i>
**SELECT** * **FROM** companies  
**LEFT JOIN** jurisdictions **ON** (companies.company_jurisdiction_id = jurisdictions.jurisdiction_id)  
**LEFT JOIN** tax_havens **ON** (jurisdictions.jurisdiction_tax_haven_id = tax_havens.tax_haven_id)  
**ORDER BY** companies.company_untraceable **DESC**, tax_havens.tax_haven_secrecy_score **DESC**  
</i>

--
Timeline of a activity in terms of granting of licences and transfers
of ownership

<i>
**SELECT** * **FROM** transfers;  
</i>