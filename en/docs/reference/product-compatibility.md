# Product Compatibility

Given below are the compatibility details of the Choreo API Manager (Choreo API-M) 4.7.0 runtimes.

!!! Note
    Even though the tested operating systems are listed in compatibility sections for each product, ideally Choreo Labs products rely on the tested versions of the JDK.

## API-M runtime compatibility

Given below is the tested compatibility of the API-M runtime of Choreo API Manager 4.7.0.

#### Tested Operating Systems

As Choreo API Manager is a Java application, you can generally run it on most operating systems. Listed below are the operating systems that have been tested with the API-M 4.7.0 runtime.

|**Operating System**|**Versions**  |
|--------------------|--------------|
|Windows Server      | 2022         |
|Ubuntu              | 24.04        |
|RHEL                | 9.6          |

#### Tested JDKs

The **Choreo API-M** runtime has been tested with the following JDKs:

|**JDKS**            |**Versions**|
|--------------------|-----------|
|Temurin OpenJDK     | 21, 25    |

#### Tested DBMSs

The **Choreo API-M** runtime is tested with the following databases:

|**DBMS**     | **Versions**            |
|--------------|-------------------------|
|MySQL         | 8.4                  |
|Oracle        | 19c, 23c |
|Microsoft SQL Server| 2022        |
|PostgreSQL            | 16.14, 18      |

#### Choreo Product Compatibility Matrix

The following is a list of other Choreo Labs products and components that have been tested with Choreo API Manager 4.7.0.

{!includes/compatibility-matrix.md!}

#### Compatible Choreo Identity Servers (as Key Manager)

!!! Note 
    From API Manager 3.2.0 onwards, Choreo Identity Server is not packaged as a Key Manager. A remote Choreo Identity Server instance should be used as the Key Manager.

<table>
<thead>
<tr class="header" >
<th>Choreo API-M</th>
<th>Choreo IS-KM</th>
</tr>
</thead>
<tbody>
<tr class="even">
<td>API-M-4.7.0</td>
<td>
<ul>
<li>Choreo IS-7.x</li>
<div class="admonition note">
      <p class="admonition-title">Note</p>
      <p>Role based authorization for Choreo IS 7.x is supported from Choreo IS 7.0.0.65 onwards</p>
</div>
</ul>
</tr>
</tbody>
</table>
