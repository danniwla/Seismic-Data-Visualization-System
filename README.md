# Seismic Data Visualization System for Mexico

## Description
This project is a seismic data visualization system designed to provide insights into seismic activity in Mexico. It utilizes a combination of PHP, JavaScript, Docker, and PostgreSQL to create an interactive platform for visualizing seismic data sourced from the Servicio Sismológico Nacional (SSN) and the Instituto Nacional de Estadística y Geografía (INEGI).

## Technologies Used
- **PHP**: Server-side scripting language for web development.
- **JavaScript**: Client-side scripting for interactive web features.
- **Docker**: Containerization platform to streamline deployment and management of applications.
- **PostgreSQL**: Open-source relational database for storing seismic data.
- **SSN Data**: Data provided by the Servicio Sismológico Nacional.
- **INEGI Data**: Statistical data provided by the Instituto Nacional de Estadística y Geografía.

## Installation

Requirements: Git, Docker Desktop and Docker Compose.

```bash
git clone https://github.com/danniwla/Seismic-Data-Visualization-System.git
cd Seismic-Data-Visualization-System
docker compose up -d --build
```

The PostgreSQL service initializes the `datawarehouse` database using the SQL scripts in `sql/` when its data volume is empty. Initial loading may take several minutes. Existing volumes retain their data; do not delete them merely to restart the application.

```bash
docker compose ps
docker compose exec db pg_isready -U postgres -d datawarehouse
```

The web service connects to PostgreSQL using the internal hostname `db` and port 5432. Ensure host ports 80 and 5433 are available before starting the services.

## Usage

Open [http://localhost/vista.html](http://localhost/vista.html) after initialization. The dashboard provides seismic, population and economic views. The local PHP/PostgreSQL version is required for database-backed filters; a static publication cannot execute PHP.

## Data warehouse

The local database was verified with the following counts:

| Table | Rows |
|---|---:|
| dim_sismos | 319592 |
| dim_tiempo | 319592 |
| dim_zonas | 32 |
| dim_economia | 32 |
| fact_impacto_sismos_imputed | 196576 |

These counts describe the tested local dataset, not a live feed. The fact table contains 196576 distinct seismic event identifiers in the tested snapshot.

## Academic contribution: advanced seismic filters

This fork implements an improvement in `src/std.php` for the database coursework at ESCOM-IPN.

| Before | After |
|---|---|
| Year filter | Start and end dates |
| Minimum magnitude | Minimum and maximum magnitude |
| No depth range in the main filter | Minimum and maximum depth |
| No state selector in the main filter | Recorded state selector |
| Basic filtering | Range validation and reset controls |

The map and statistics respond to the selected filters. The existing warehouse schema and other dashboard views are preserved.

Implementation: [commit 5df6f92](https://github.com/danniwla/Seismic-Data-Visualization-System/commit/5df6f92).

### Before and after evidence

**Original interface**

![Original filters and map](docs/evidencias/antes/02_mapa_filtros_originales.png)

![Original statistics](docs/evidencias/antes/01_estadisticas_originales.png)

Additional original views: [economic charts](docs/evidencias/antes/03_graficas_economicas_originales.png) and [population distribution](docs/evidencias/antes/04_distribucion_poblacional_original.png).

**Improved interface**

![Advanced filters](docs/evidencias/despues/01_filtros_avanzados.png)

![Filtered results](docs/evidencias/despues/02_resultados_filtrados.png)

### Validation

The test case selected Oaxaca, dates from 2020-01-01 to 2020-12-31, magnitude from 5 to 7 and depth from 0 to 100 km.

```sql
SELECT COUNT(*) AS total_sismos, MAX(s.magnitud) AS magnitud_maxima
FROM fact_impacto_sismos_imputed f
JOIN dim_sismos s ON f.id_sismo = s.id_sismo
JOIN dim_tiempo t ON f.id_tiempo = t.id_tiempo
WHERE t.fecha BETWEEN '2020-01-01' AND '2020-12-31'
  AND s.magnitud BETWEEN 5 AND 7
  AND s.profundidad BETWEEN 0 AND 100
  AND s.nombre_estado = 'Oaxaca';
```

Observed PostgreSQL result: **11 events, maximum magnitude 6.0**. The event count matches the dashboard.

| Test | Result |
|---|---|
| PHP syntax check (`php -l`) | Passed |
| Combined filters | Passed |
| Change state to Guerrero | Passed |
| Invalid magnitude range (8 to 7) | Passed: rejected |
| Reset filters | Passed |
| SQL event count comparison | Passed |

### Future work

The scope of this submission is the advanced filtering improvement. Further enhancements to the existing interactive map, additional dynamic charts and statistics, and export to CSV, Excel or PDF remain proposals and are not claimed as implemented contributions.

## Data Sources
- **Servicio Sismológico Nacional (SSN)**: Provides seismic activity data in Mexico. This application uses an imported historical dataset.
- **Instituto Nacional de Estadística y Geografía (INEGI)**: Provides statistical data related to geographical and demographic information.

## Contributing
Contributions are welcome! Please follow these steps:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Make your changes and commit them (`git commit -m 'Add new feature'`).
4. Push to the branch (`git push origin feature-branch`).
5. Open a pull request.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Citar este trabajo
Si utiliza este repositorio en su trabajo, por favor cite el artículo asociado:

- DOI: 10.24275/AZC2026E1004
- Enlace: https://doi.org/10.24275/AZC2026E1004

BibTeX sugerido:

```bibtex
@article{Villa Vargas_Hurtado Avilés_Climent Hernández_2026, title={Cuando México tiembla: la historia contada por los datos}, volume={4}, url={https://azcatl.azc.uam.mx/index.php/azcatl/article/view/75}, DOI={10.24275/AZC2026E1004}, abstractNote={&amp;lt;p&amp;gt;Los sismos son un fenómeno natural impredecible y con un alto impacto. En México, el Servicio Sismológico Nacional genera información detallada de los sismos ocurridos en el país. Aunque valiosa, esta información no siempre es fácil de comprender debido al nivel técnico. Este trabajo propone un sistema que transforma la información sísmica en representaciones visuales, lo que facilita el análisis; adicionalmente, puede relacionar información sísmica con información demográfica y económica del Instituto Nacional de Estadística y Geografía para realizar análisis más amplios. Para garantizar el acceso a este sistema, se utilizan tecnologías abiertas y distribución libre a todos los usuarios interesados.&amp;lt;span class=&amp;quot;Apple-converted-space&amp;quot;&amp;gt; &amp;lt;/span&amp;gt;&amp;lt;/p&amp;gt;}, number={6}, journal={AZCATL Revista de Divulgación en Ciencias, Ingeniería e Innovación }, author={Villa Vargas, José Manuel and Hurtado Avilés, Gabriel and Climent Hernández, José Antonio}, year={2026}, month={mar.}, pages={28–33} }
```