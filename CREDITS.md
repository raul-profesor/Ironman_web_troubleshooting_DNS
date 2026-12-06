# Créditos y licencias de las imágenes

Todas las fotografías de este proyecto proceden de
**[Wikimedia Commons](https://commons.wikimedia.org/)** y se distribuyen bajo
licencias de contenido libre. Se han descargado y **reducido a 960 px de ancho**
para el despliegue del laboratorio.

Los datos de títulos, tiempos y récords proceden de
[Wikipedia: Ironman World Championship](https://en.wikipedia.org/wiki/Ironman_World_Championship)
(texto bajo licencia CC BY-SA 4.0).

Los datos completos en formato machine-readable están en
[`img/manifest.json`](img/manifest.json).

---

## Hombres — Top 10 por número de títulos

| Atleta | Fichero | Licencia | Autor | Fuente |
|---|---|---|---|---|
| Dave Scott | `dave-scott.jpg` | Dominio público | Active | [Commons](https://commons.wikimedia.org/wiki/File:Dave_Scott_Pic.jpg) |
| Mark Allen | `mark-allen.jpg` | CC BY 2.0 | TriathleteFood | [Commons](https://commons.wikimedia.org/wiki/File:MarK_Allen.jpg) |
| Craig Alexander | `craig-alexander.jpg` | CC BY 2.0 | Raniel Diaz | [Commons](https://commons.wikimedia.org/wiki/File:Craig_Alexander_3.jpg) |
| Jan Frodeno | `jan-frodeno.jpeg` | CC BY-SA 4.0 | Jürgen Matern | [Commons](https://commons.wikimedia.org/wiki/File:Jan_Frodeno_2015_Ironman_European_Championship_Frankfurt.jpeg) |
| Patrick Lange | `patrick-lange.jpg` | CC BY-SA 4.0 | Marcel Hilger | [Commons](https://commons.wikimedia.org/wiki/File:Patrick_Lange_IM_Kraichgau_2015.jpg) |
| Chris McCormack | `chris-mccormack.jpg` | CC BY-SA 2.0 DE | Lrarh | [Commons](https://commons.wikimedia.org/wiki/File:Chris_McCormack_wins_2007_Challenge_Roth.jpg) |
| Luc Van Lierde | `luc-van-lierde.jpg` | CC BY-SA 4.0 | Steven Fruitsmaak | [Commons](https://commons.wikimedia.org/wiki/File:Luc_Van_Lierde_(BEL)_2008.jpg) |
| Normann Stadler | `normann-stadler.jpg` | CC BY-SA 4.0 | Jürgen Matern | [Commons](https://commons.wikimedia.org/wiki/File:Normann_Stadler_2006_Ironman_European_Championship_Frankfurt_Run.jpg) |
| Scott Tinley | `scott-tinley.jpg` | CC0 | Wibramuc | [Commons](https://commons.wikimedia.org/wiki/File:Scott_Tinley_at_Ironman_Hawaii_1999.jpg) |
| **Peter Reid** | *sin fotografía* | — | — | — |

## Mujeres — Top 10 por número de títulos

| Atleta | Fichero | Licencia | Autor | Fuente |
|---|---|---|---|---|
| Paula Newby-Fraser | `paula-newby-fraser.jpg` | CC BY-SA 3.0 | Pattymooney | [Commons](https://commons.wikimedia.org/wiki/File:Paula_Newby-Fraser_Encinitas_1991_Photo_by_Patty_Mooney2.jpg) |
| Natascha Badmann | `natascha-badmann.jpg` | CC BY-SA 3.0 | Christian Jansky | [Commons](https://commons.wikimedia.org/wiki/File:Natascha_Badmann_(AUT)_2012.jpg) |
| Daniela Ryf | `daniela-ryf.jpg` | CC BY-SA 3.0 | Martinp1 | [Commons](https://commons.wikimedia.org/wiki/File:Daniela_Ryf_1.jpg) |
| Chrissie Wellington | `chrissie-wellington.jpg` | CC BY-SA 2.0 | Mariano Kamp | [Commons](https://commons.wikimedia.org/wiki/File:Chrissie_Wellington.jpg) |
| Mirinda Carfrae | `mirinda-carfrae.jpg` | CC0 | Wibramuc | [Commons](https://commons.wikimedia.org/wiki/File:Mirinda_Carfrae_(AUS)_2014.jpg) |
| Erin Baker | `erin-baker.jpg` | CC0 | Sjakkelien Vollebregt | [Commons](https://commons.wikimedia.org/wiki/File:EK_triathlon_in_Almere_Nieuwzeelandse_Erin_Baker_,_de_beste_vrouw,_na_de_finish,_Bestanddeelnr_933-3994.jpg) |
| Anne Haug | `anne-haug.jpg` | CC BY-SA 3.0 | Frankie Fouganthin | [Commons](https://commons.wikimedia.org/wiki/File:Anne_Haug_(nr_1)_in_Stockholm_2013.jpg) |
| Chelsea Sodaro | `chelsea-sodaro.jpg` | CC BY-SA 4.0 | Dacoucou | [Commons](https://commons.wikimedia.org/wiki/File:Chelsea_Sodaro.jpg) |
| **Lori Bowden** | *sin fotografía* | — | — | — |
| **Sylviane Puntous** | *sin fotografía* | — | — | — |

---

## Atletas sin fotografía disponible

**Peter Reid**, **Lori Bowden** y **Sylviane Puntous** no tienen imagen en
Wikimedia Commons. En lugar de sustituirlos por una foto de otro atleta (lo que
sería incorrecto) o por una imagen genérica, la web muestra una **tarjeta de
iniciales** generada con CSS a partir del nombre. El dato del atleta es
correcto; lo que falta es la fotografía.

---

## Licencias

- **CC0 / Dominio público** — uso libre sin atribución (se atribuye por cortesía).
- **CC BY 2.0** — https://creativecommons.org/licenses/by/2.0/
- **CC BY-SA 2.0 DE** — https://creativecommons.org/licenses/by-sa/2.0/de/deed.es
- **CC BY-SA 3.0** — https://creativecommons.org/licenses/by-sa/3.0/
- **CC BY-SA 4.0** — https://creativecommons.org/licenses/by-sa/4.0/

Las licencias CC BY y CC BY-SA **exigen** mantener la atribución. Esta página de
créditos y el fichero `img/manifest.json` la mantienen.

---

## Cómo regenerar las imágenes

Las imágenes se pueden volver a descargar desde Commons con:

```bash
# Descargar la versión reducida (960 px) de un fichero
curl -sSL -A "Mozilla/5.0 (X11; Linux x86_64)" \
     -H "Referer: https://commons.wikimedia.org/" \
     -o app/img/mark-allen.jpg \
     "https://commons.wikimedia.org/wiki/Special:FilePath/MarK%20Allen.jpg?width=900"
```

> **Nota:** Wikimedia Commons exige un `User-Agent` identificable y aplica límites
> de peticiones automatizadas. Si una descarga devuelve un error 403 con un
> mensaje sobre la "robot policy", espera unos segundos y reintenta: es
> limitación de peticiones, no un problema con el fichero.
