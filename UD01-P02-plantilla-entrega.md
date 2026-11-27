# Entrega Práctica UD01 · Auditoría y fortificación Asesoría y Gestoría Bahía

- **Nombre y apellidos del alumno/a:** Jose Jesús Martín Olmo
- **Grupo:** 2º SMR
- **Fecha de realización:** 27/11/2026

---

### Actividad 1 · Mecanismos y objetivos de la seguridad informática

| ID | Mecanismo | Objetivo principal (C, I, D, NR) | Física / Lógica | Activa / Pasiva | Justificación |
|:---|:---|:---:|:---:|:---:|:---|
| 1.1 | Cerradura electrónica RFID rack | NR | F | A | Este mecanismo estabelce seguridad de los activos almacenados sobre personas no autorizadas. Este es una elemento **físico** que requiere de una tarjeta identificativa o clave. Es un elemento **Activo** previniendo que se tenga acceso directo ante cualquier persona.
| 1.2 | VPN IPsec teletrabajo | C | L | P | Este sistema protege la localización del personal autorizado durante su transmisión sin que otros oyentes/atacantes intercepten la transmisión. Este es una elemento **lógico** ya que se encuentra integrado en la seguridad de la red. Es un elemento **pasivo** debido que minimiza la posibilidad durante la transmisión que oyentes/atacantes tengan la máxima dificultad de interceptarlo. |
| 1.3 | Matriz RAID 1 servidor | I | F | P | Protege todo el almacenamiento pueda ser modificada desde el exterior. Este es un elemento **físico** que lo protege ante adversidades del espacio, climáticas hasta el factor humano. Este elemento es **pasivo**, ya que minimiza de la mejor manera los daños que reciba durante las adversidades. |
| 1.4 | Parches automáticos medianoche | I | L | P | Es una medida de actualización sobre el sistema operativo ó aplicación sosbre la vulnerabilidades localizadas en ese momento, en esa actualidad y permanezca segura a largo plazo. Es un elemento **Lógico** ya que este se integra en el sistema emisor y sobre el resto de los sistemas receptiores que adquieran el parche. Es un elemento **pasivo** ya que minimiza la posibilidad que concurra un ataque hasta su próximo parche/actualización. |
| 1.5 | Copias periódicas en la nube | D | L | p | Mantiene sus activos disponibles desde su úkltimo guardado. Esta medida **lógicia** se integra en los servidores, sobre estas mismas ordenes programadas cada "x" tiempo. Este elemento es **pasivo**, logrando que no se pierda por completo sus activos ante una adversidad de los servidores ó ante apagones. |

---

### Actividad 2 · Cadena del incidente de seguridad

1. **Activos afectados:**
   - Activo 1: Las credenciales de sus clientes.
   - Activo 2: Infromación bancaria y nóminas.
2. **Amenaza:** El atacante.
3. **Vulnerabilidad y clasificación:** El servicio que ejecuta una versións del SO obsoleta. Este es clasificado como "Conocida en software instalado" ya que esta vulnerabilidad está registrada por la base de datos nacional con su identificativo CVE desde un año.
4. **Riesgo previo:** La probabilidad de que el atacante se aprovecehe de la vulnerabilidad conocida.
5. **Ataque:** El atacante ejecutó un exploit público automatizado, sobrepasando la pantalal de acceso.
6. **Impacto:**
   - Impacto cuantitativo: Todos aquellos activos bancarios, nominas y sanciones hasta 4.100€
   - Impacto cualitativo: Implicó una serie de daños por bloqueos de ficheros contables, eliminación de los registros por la auditoria, impidiendo las diferente declaraciones tributarias del lunes y provocando sanciones administrativas por presentaciones fuera de plazo y la apaertura de expedientes sancionados ante la AEPD por fuga de datos de carácter personal.

---

### Actividad 3 · Plan de contingencia

1. **Clasificación de medidas:**
   - Medida A: Recuperación
   - Medida B: Emergencia
   - Medida C: Respaldo
   - Medida D: Emergencia
   - Medida E: Emergencia
   - Medida F: Respaldo
2. **Diferencia entre plan de emergencia y plan de recuperación:**

---

### Actividad 4 · Software malicioso y test de intrusión

#### 4.1. Diagnóstico de malware
- **Caso 1:**
  - Tipo de malware: Tryoyano
  - Justificación (archivo anfitrión e intervención usuario): Requiere de la intervención del usuario, de tal manera que el atacante se aprovechó de la medida de **la ingienería social** para que el usuario adquiriese esa confianza sobre la "web oficial" (el Cebo) y el atacante pudiese acceder a su sistema apra instalar un software malicioso.

- **Caso 2:**
  - Tipo de malware: Guasano
  - Justificación (archivo anfitrión e intervención usuario): No requiere de ningún afitrión, ya que este malware se propaga mediante el tráfico de la red.
- **Medida preventiva para Caso 2:** Supongo que se debería de haber aplicado un control exhaustivo mediante el servicio del FireWall (Cortafuegos) que concentre la comunicación de la entidad entre únicamente entre otras entidades de confianza y aplique en cada uno de sus equipos un antivirus con la posibilidad completa del abanico de malwares existentes.

#### 4.2. Secuenciación de test de intrusión
- Secuencia ordenada cronológicamente (letras):
- Fases correspondientes:
  - Acción **Z**: Fase Footprinting
  - Acción **w**: Fase Fingerprinting
  - Acción **Y**: Fase de busqueda de vulnerabilidades
  - Acción **X** : Fase de parcheo/informe
  

---

### Actividad 5 · Contraseñas e identificación digital

#### 5.1. Contraseñas
1. **Comparativa de seguridad frente a fuerza bruta:**

- La seguridad es el conjunto de medios como de controles para proteger la integridad de toda la infromación que dicho usuario y ppropietario controla.

- Los ataques de fuerza bruta es el medio capaz mediantes algoritmos matemáticos de repeticiones de infinidades de combinaciones abedecedarios para conocer la contraseña del ususario.


2. **Política de contraseñas (3 reglas):**
   - Regla 1: **Contraseña de una longitud mínima 8**.
   - Regla 2: **Contraseña completa con todas sus variedades de carácteres**.
   - Regla 3: **Dicha contraseña no ha de ser conocida por nadie nada más que tú**.

#### 5.2. Identificación digital
3. **Mecanismos aplicados:**
   - Trámite A: Para llevar acabo un aaceso a una sede electrónica, mediante un documento electrónico que relaciona la identidad del usuario, completando unas credenciales y otras jutificiaciones. 

   - Trámite B: Es la verificación que se vincula entre las dos personas diciendo quienes dicen ser, acordando quien lleva su autoría, la integridad sobre dicho documento.

4. **Objetivo de seguridad garantizado y diferencia con usuario/contraseña:**

