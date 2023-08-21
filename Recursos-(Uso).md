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

# Cliente
Existen algunos servicios del web service que exponen funcionalidad del cliente en sí.
## [Sections](https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/client/sections/sections.ts)
Este recurso simplemente trae la lista de todas las secciones que, teóricamente, un cliente de autogestión puede acceder o entrar. Se corresponde de forma directa con las secciones que dispone la app oficial de autogestión de la universidad. Con esto se puede conocer, por ejemplo, cuando se habilita para inscripción a exámen, inscripción a cursado, etcétera.

```ts
// Para conocer campos, ver: https://github.com/punteroo/autogestion-frvm/blob/master/src/packages/client/sections/sections.ts#L3-L43
// Traer un listado de secciones disponibles, y ver si están habilitadas para que las renderice luego un (supuesto) front
const secciones: Array<ClientSection> = await Autogestion.sections.fetchAll();
```