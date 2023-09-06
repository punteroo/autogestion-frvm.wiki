Una vez autenticada la instancia, se pueden acceder a los distintos recursos disponibles como propiedades y desde ahí sus métodos de mutación (buscar, inscribir, etcétera) dependiendo el recurso específico.

# Datos Personales
Por alguna razón, el web service devuelve los detalles personales del alumno en conjunto con algunas consultas de recursos. Sería digno implementar que esto se persista en algún lado al momento de autenticarse, pero requerirá de una petición un tanto inútil al momento de autenticar. Esto queda pendiente.

Si se quisiera conocer los datos personales que tiene registrado autogestión sobre tí, vea cualquier recurso que responda con [`HttpResponse<T>`](https://github.com/punteroo/autogestion-frvm/blob/master/src/types/http.resource.response.ts) y acceda a [`persona`](https://github.com/punteroo/autogestion-frvm/blob/ae9f1a143d7726263fab317467e717e08a745d38/src/types/student/student.types.ts#L20-L55).

# Course (Cursos)
## [Calendar](https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/course/calendar/course.calendar.ts)
Representa los recursos de calendario (horarios de cursado) del alumno autenticado. Se puede obtener el resultado de horarios de cursado calleando `fetch()` sobre la instancia correcta.

```ts
// Para conocer campos, ver: https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/course/calendar/course.calendar.ts#L4-L48
// Obtiene los horarios de cursado (crudos) desde tu autogestión.
const horariosCursado: Array<CourseCalendarEntry> = await Autogestion.calendar.fetch();

// Opcionalmente podes formatearlos en algo más legible.
const horariosCursadoFormat = horariosCursado.format();
```

## [Student](https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/course/student/course.student.ts)
Recurso que engloba aquellas cosas que dependen del estudiante. Generalmente sirve las materias/estado académico del alumno.

```ts
// Para conocer campos, ver: https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/course/student/course.student.ts#L38-L102
// Traer mis materias en curso para la instancia de autogestión autenticada (Solamente las que curso ACTUALMENTE)
const { detalles: estadoAcademico } = await Autogestion.courses.student.fetchActive();

// Traer mi historico de materias cursadas (todas las materias que cursé incluso las que ya terminé)
const { detalles: historicoAcademico } = await Autogestion.courses.student.fetchHistoric();
```

# Exams (Exámenes)
## [Rendidos](https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/exam/exam.status.ts)
Este recurso engloba todos los exámenes rendidos en el pasado y sus resultados registrados. Actuálmente solo permite fetchear información y ver tu histórico de materias rendidas.

Próximamente esto incluirá poder registrarse/inscribirse a exámenes finales.

```ts
// Para conocer campos, ver: https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/exam/exam.status.ts#L34-L75
// Traer todos los exámenes finales que rendí desde que comencé la carrera
const { detalles: examenesRendidos } = await Autogestion.exams.taken.fetch();
```

## Administración de Exámenes
El web service de Autogestión ofrece una interfáz donde puedes administrar tus cursos que disponen de exámenes. La sección de inscripción a exámenes se activa entre ciertos rangos del año, generalmente es en las mesas de exámen móvil y fijas (Febrero y Marzo, Mayo, Julio y Agosto, Septiembre, Diciembre). Dependiendo del **calendario académico vigente** que publica la universidad dependerá de cuando podrás administrar tus exámenes y inscribirte.

Si intentas usar este recurso fuera de horario, serás pateado por el mismo web service. Siempre puedes handlear los errores de la librería tú mismo. 

Para poder inscribirte a exámenes, debes primero visualizar cuáles tienes disponibles, para luego ver sus turnos y recién allí realizar la inscripción. Siempre puedes anular tus inscripciones en cualquier momento, siempre y cuando la hayas hecho obviamente.

### Ejemplo de Proceso de Inscripción y Desinscripción Completo
```ts
import Autogestion from "autogestion-frvm";

// Instanciar nuevo cliente (con legajo y hash)
const client = new Autogestion("mi-legajo");

// Al usar el hash como método de autenticación, el objeto student siempre será null.
client.authenticate('mi-hash-de-alumno').then(async (student) => {
    try {
        // Traer todos los exámenes disponibles acorde a mi cuenta de alumno.
        const { materias: availableExams } = await client.exams.inscriptions.fetchAvailableExams();

        console.log(`Disponibles para inscripción: ${availableExams.length}`);

        // Buscar una materia dentro de toda la lista. Hardcodee el código de Taller de Programación, pero puedes buscar por la forma que quieras.
        const taller = availableExams.find((exam) => exam.codigoMateria === '683');

        // Si se encontró la materia...
        if (taller) {
            console.log(`Materia de Taller encontrada: ${taller.nombreMateria} | Inscripto: ${taller.inscripto}`);

            // Destructurar datos de la materia para formar la petición de turnos.
            const { especialidad, plan, codigoMateria } = taller;

            try {
                // Buscar turnos disponibles para esta materia.
                // Si no pudieras inscribirte a exámen de esta materia, este método te lanzaría un error informándote porqué.
                const { detalles: turns } = await client.exams.inscriptions.fetchTurnsForExam(especialidad, plan, codigoMateria);

                console.log(`Cantidad de Turnos: ${turns.length} | Turnos: ${JSON.stringify(turns)}`);

                // Buscar el turno de la noche.
                const turn = turns.find((turn) => turn.horariosDisponibles.includes('NOCHE'));

                if (turn) {
                    console.log('Turno disponible: ', turn.fechaExamen, turn.tribunal, turn.horariosDisponibles, turn.nombreTribunal);

                    // Inscribirse al turno de la noche.
                    const enrollment = await client.exams.inscriptions.enroll(taller, turn, turn.horariosDisponibles[0]);

                    console.log(`Inscripto con éxito a ${taller.nombreMateria}: ${JSON.stringify(enrollment)}`);

                    // Traerse de nuevo los disponibles para ver si está inscripto, ya que la API no te devuelve el estado de inscripción en la materia misma.
                    // En teoría podrías ahorrarte esto asignando los valores que devuelve "enrollment" a "taller", pero para este ejemplo no lo complejizo más que solo re-peticionando.
                    const { materias: availableExams } = await client.exams.inscriptions.fetchAvailableExams();

                    // Buscar la materia de nuevo.
                    const tallerInscripto = availableExams.find((exam) => exam.codigoMateria === '683');

                    console.log(`Materia de Taller encontrada: ${tallerInscripto!.nombreMateria} | Inscripto: ${tallerInscripto!.inscripto}`);

                    // Desinscribirse de la materia, ahora que sí tiene los datos de inscripción cargados.
                    const voided = await client.exams.inscriptions.voidEnrollment(tallerInscripto!);

                    console.log(`Desinscripción exitosa: ${JSON.stringify(voided)}`);
                }
            } catch (e) {
                // Algo pasó mientras buscabas los turnos, lo más probable es que no puedas inscribirte a esta materia.
                console.error(`Fallo crítico al buscar turnos disponibles para ${taller.nombreMateria}: ${e.message}`);
                throw e;
            }
        }
    } catch (e) {
        // Algo paso mientras se buscaban los exámenes disponibles (seguro la sección está deshabilitada o tu sesión es inválida)
        console.error(`Fallo crítico al buscar exámenes disponibles: ${e.message}`);
        throw e;
    }
});
```

La salida de todo este proceso es algo así:
```
Disponibles para inscripción: 45

Materia de Taller encontrada: Taller de Programación (Elec.) | Inscripto: null

Cantidad de Turnos: 1 | Turnos: [{"fechaExamen":"2023-09-12T03:00:00Z","tribunal":"01","nombreTribunal":"Villa María","habilitadoManana":"0","habilitadoTarde":"0","habilitadoNoche":"1","turno":"6","horarioSeleccionado":null,"horariosDisponibles":["NOCHE"]}]

Turno disponible:  2023-09-12T03:00:00Z 01 [ 'NOCHE' ] Villa María

Inscripto con éxito a Taller de Programación (Elec.): {"materia":{"especialidad":"5","plan":"2008","codigoMateria":"683","anioMateria":"3","nombreMateria":"Taller de Programación (Elec.)","nombreMateriaLargo":"Taller de Programación (Elec.)","inscripto":null,"turno":"0","fechaExamen":null,"horarioTeorico":null,"horarioPractico":null,"tribunal":"0","nombreTribunal":null,"edificio":null,"checksum":null,"horario":"0","impreso":null,"auditoria":null,"materia":{"nombre":"Taller de Programación (Elec.)","codigoAcademico":"683"}},"fecha":{"fechaExamen":"2023-09-12T03:00:00Z","tribunal":"01","nombreTribunal":"Villa María","habilitadoManana":"0","habilitadoTarde":"0","habilitadoNoche":"1","turno":"6","horarioSeleccionado":"NOCHE","horariosDisponibles":["NOCHE"]},"dato":{"checksum":"21EIR8","fechaExamen":"2023-09-12T03:00:00Z","horarioTeorico":"18:00","horarioPractico":"18:00","aula":"0 Central","inscripto":"martes 12 de setiembre - Noche - Villa María"}}

Materia de Taller encontrada: Taller de Programación (Elec.) | Inscripto: martes 12 de setiembre - Noche - Villa María

Desinscripción exitosa: {"resultado":true,"mensaje":"La inscripción a examen ha sido anulado correctamente"}
```

# Cliente
Existen algunos servicios del web service que exponen funcionalidad del cliente en sí.
## [Sections](https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/client/sections/sections.ts)
Este recurso simplemente trae la lista de todas las secciones que, teóricamente, un cliente de autogestión puede acceder o entrar. Se corresponde de forma directa con las secciones que dispone la app oficial de autogestión de la universidad. Con esto se puede conocer, por ejemplo, cuando se habilita para inscripción a exámen, inscripción a cursado, etcétera.

```ts
// Para conocer campos, ver: https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/client/sections/sections.ts#L3-L43
// Traer un listado de secciones disponibles, y ver si están habilitadas para que las renderice luego un (supuesto) front
const secciones: Array<ClientSection> = await Autogestion.sections.fetchAll();
```