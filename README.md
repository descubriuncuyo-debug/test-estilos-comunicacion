<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Actividad 1: Cuestionario Estilos de Comunicación</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body {
            font-family: 'Trebuchet MS', Arial, sans-serif;
            color: #2d2d2d;
        }
        @media print {
            body { background: white; color: black; padding: 0; }
            #btn-acciones-finales, .navbar, footer, .no-print { display: none !important; }
            #pantalla-resultados { background: white !important; box-shadow: none !important; padding: 0 !important; margin: 0 !important; }
            .bg-white { border: none !important; }
        }
    </style>
</head>
<body class="bg-amber-50 min-h-screen py-12 px-4">

    <div class="max-w-[1000px] mx-auto bg-[#FFF7D6] rounded-[18px] overflow-hidden shadow-[0_3px_12px_rgba(0,0,0,0.08)] relative">
        
        <!-- Barra superior degradada -->
        <div style="height: 18px; width: 100%; background: linear-gradient(to right, #E49A00 0%, #F7C40D 45%, #FFD84A 80%, #FFF7D6 100%);"></div>
        
        <div class="p-6 sm:p-12">
            <!-- Encabezado fijo institucional -->
            <div class="flex justify-between items-start mb-8 border-b border-amber-200 pb-4">
                <div style="color: #e49a00; font-weight: bold; font-size: 14px; line-height: 1.1;">
                    ORIENTACIÓN<br>VOCACIONAL
                </div>
                <div style="color: #7a7a7a; font-weight: bold; font-size: 14px; text-align: right; line-height: 1.1;">
                    MÓDULO<br>INTRODUCTORIO
                </div>
            </div>

            <!-- PANTALLA DE INICIO -->
            <div id="pantalla-registro">
                <h1 style="font-size: 34px; line-height: 1.15; color: #e49a00; margin: 0 0 30px 0; font-weight: bold;">
                    Actividad 1: ¿Cómo me comunico con los demás?
                </h1>
                
                <div style="background: rgba(255,255,255,0.65); border-radius: 18px; padding: 25px; margin-bottom: 28px;">
                    <p style="margin: 0; line-height: 1.8; font-size: 18px;">
                        La comunicación es el puente clave para interactuar con el mundo, expresar nuestras ideas y construir nuestro futuro personal y profesional. Cada persona tiene una forma particular de conversar, escuchar e intercambiar mensajes.
                    </p>
                    <p style="margin-top: 12px; line-height: 1.8; font-size: 18px;">
                        Este cuestionario consta de <strong>68 afirmaciones</strong> diseñadas para identificar tus preferencias al comunicarte, clasificándolas en cuatro perfiles principales: <strong>Funcional, Normativo, Analítico e Intuitivo</strong>. No hay respuestas correctas ni incorrectas, responde de la forma más honesta posible según tu comportamiento habitual.
                    </p>
                </div>

                <div style="background: rgba(255,255,255,0.60); border-left: 8px solid #F7C40D; border-radius: 12px; padding: 20px; margin-bottom: 32px;">
                    <h3 style="margin: 0 0 12px 0; color: #e49a00; font-size: 19px; font-weight: bold;">Escala de Frecuencia</h3>
                    <p style="margin: 0 0 12px 0; font-size: 16px;">Asigna un puntaje de acuerdo con la frecuencia de cada frase:</p>
                    <ul style="margin: 0; padding-left: 20px; font-size: 16px; line-height: 1.8;">
                        <li><strong>0 - Nunca o casi nunca:</strong> No te identificas o casi nunca actúas así.</li>
                        <li><strong>1 - A veces:</strong> Lo haces u ocurre de forma ocasional.</li>
                        <li><strong>2 - Muchas veces:</strong> Es una conducta frecuente en ti.</li>
                        <li><strong>3 - Casi siempre o siempre:</strong> Describe perfectamente tu proceder habitual.</li>
                    </ul>
                </div>

                <div class="text-center bg-white/40 p-6 rounded-xl border border-amber-200">
                    <p class="text-lg mb-4 font-bold text-gray-700">Presiona el botón para comenzar el cuestionario automatizado.</p>
                    <button onclick="iniciarCuestionario()" style="background: #e49a00; color: #ffffff; font-weight: bold; font-size: 18px; padding: 14px 40px; border-radius: 10px; border: none; cursor: pointer; transition: background 0.2s;" class="hover:bg-[#c98800] shadow-md">
                        Comenzar Cuestionario →
                    </button>
                </div>
            </div>

            <!-- PANTALLA DEL TEST -->
            <div id="pantalla-test" class="hidden">
                <div class="mb-6">
                    <div class="flex justify-between font-bold text-gray-600 mb-2 text-sm">
                        <span id="txt-progreso-bloque">Bloque 1 de 7</span>
                        <span id="txt-progreso-porcentaje">0% Completado</span>
                    </div>
                    <div class="w-full bg-amber-200/50 rounded-full h-3 overflow-hidden">
                        <div id="barra-progreso" style="background: #E49A00; height: 12px; width: 0%; transition: width 0.3s ease;"></div>
                    </div>
                </div>

                <!-- Contenedor dinámico de preguntas -->
                <div id="contenedor-preguntas" class="space-y-4"></div>

                <!-- Botones de Navegación -->
                <div class="flex justify-between items-center mt-8 pt-4 border-t border-amber-200">
                    <button id="btn-anterior" onclick="cambiarBloque(-1)" style="background: white; color: #2d2d2d; font-weight: bold; padding: 12px 25px; border-radius: 10px; border: 2px solid #ccc; cursor: pointer; font-size: 15px;">
                        ← Anterior
                    </button>
                    <button id="btn-siguiente" onclick="cambiarBloque(1)" style="background: #e49a00; color: white; font-weight: bold; padding: 12px 35px; border-radius: 10px; border: none; cursor: pointer; font-size: 15px;">
                        Siguiente →
                    </button>
                </div>
            </div>

            <!-- PANTALLA DE RESULTADOS -->
            <div id="pantalla-resultados" class="hidden">
                <h2 style="color: #e49a00; font-size: 32px; text-align: center; margin-top: 0; margin-bottom: 5px; font-weight: bold;">📊 Tus Estilos de Comunicación</h2>
                <p id="res-metadata" style="text-align: center; color: #7a7a7a; font-size: 15px; margin-bottom: 30px; font-weight: bold;"></p>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center bg-white/80 p-6 rounded-xl border border-amber-200 mb-8">
                    <div class="w-full max-w-[340px] mx-auto aspect-square">
                        <canvas id="graficoRadar"></canvas>
                    </div>

                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse text-base">
                            <thead>
                                <tr class="border-b-2 border-amber-200 text-gray-600 font-bold">
                                    <th class="pb-3">Estilo Detectado</th>
                                    <th class="pb-3 text-center">Tu Puntaje</th>
                                    <th class="pb-3 text-right">Rango Máx.</th>
                                </tr>
                            </thead>
                            <tbody id="tabla-cuerpo" class="text-gray-800 font-medium"></tbody>
                        </table>
                    </div>
                </div>

                <!-- Descripciones -->
                <div class="bg-white/90 p-6 rounded-xl space-y-6 border border-amber-200">
                    <h3 style="color: #e49a00; font-size: 22px; font-weight: bold; border-bottom: 2px solid #FFD84A; padding-bottom: 5px; margin-bottom: 15px;">
                        ¿Qué significan tus resultados?
                    </h3>
                    
                    <div style="background: rgba(255,255,255,0.55); border-left: 6px solid #F7C40D; padding: 12px 16px; border-radius: 4px 12px 12px 4px;">
                        <h4 style="color: #e49a00; font-weight: bold; font-size: 17px; margin-bottom: 4px;">🤝 Estilo Funcional</h4>
                        <p class="text-justify text-sm leading-relaxed">Te enfocas prioritariamente en las relaciones humanas, la empatía y la escucha comprensiva. Buscas conciliar diferencias, crear un clima de confianza mutua y entender los valores de los demás. Tiendes a priorizar el bienestar grupal y la armonía interpersonal.</p>
                    </div>
                    
                    <div style="background: rgba(255,255,255,0.55); border-left: 6px solid #E49A00; padding: 12px 16px; border-radius: 4px 12px 12px 4px;">
                        <h4 style="color: #e49a00; font-weight: bold; font-size: 17px; margin-bottom: 4px;">⚖️ Estilo Normativo</h4>
                        <p class="text-justify text-sm leading-relaxed">Valoras sobre todo el orden, la estructura, la ética y las normas claras. Eres directo al expresar tus ideas, defiendes tus convicciones firmemente y buscas convencer con razones. Te orientas hacia la disciplina, la evaluación del rendimiento y el cumplimiento de metas claras.</p>
                    </div>
                    
                    <div style="background: rgba(255,255,255,0.55); border-left: 6px solid #FFD84A; padding: 12px 16px; border-radius: 4px 12px 12px 4px;">
                        <h4 style="color: #e49a00; font-weight: bold; font-size: 17px; margin-bottom: 4px;">🔍 Estilo Analítico</h4>
                        <p class="text-justify text-sm leading-relaxed">Te destaca la búsqueda constante de objetividad, lógica y precisión fundamentada. Prefieres recabar toda la información disponible y analizar las causas antes de emitir un juicio. Eres meticuloso con los detalles, buscas sintetizar ideas y te basas firmemente en hechos comprobados.</p>
                    </div>
                    
                    <div style="background: rgba(255,255,255,0.55); border-left: 6px solid #F7C40D; padding: 12px 16px; border-radius: 4px 12px 12px 4px;">
                        <h4 style="color: #e49a00; font-weight: bold; font-size: 17px; margin-bottom: 4px;">✨ Estilo Intuitivo</h4>
                        <p class="text-justify text-sm leading-relaxed">Tu comunicación es espontánea, creativa, imaginativa y dinámica. Confías en tu intuición, disfrutas romper formalismos y aportar soluciones e ideas innovadoras o diferentes. Utilizas el humor y el entusiasmo para dinamizar las conversaciones y enfrentar nuevos desafíos.</p>
                    </div>
                </div>

                <!-- Botones Finales -->
                <div id="btn-acciones-finales" style="text-align: center; margin-top: 35px; display: flex; justify-content: center; gap: 15px;">
                    <button onclick="window.print()" style="background: #e49a00; color: white; font-weight: bold; padding: 12px 30px; border-radius: 10px; border: none; cursor: pointer; font-size: 14px;" class="hover:bg-[#c98800] shadow">
                        📥 Guardar como PDF / Imprimir
                    </button>
                    <button onclick="window.location.reload()" style="background: #F7C40D; color: #2d2d2d; font-weight: bold; padding: 12px 30px; border-radius: 10px; border: none; cursor: pointer; font-size: 14px;" class="hover:bg-[#dfb00a] shadow">
                        Realizar otra consulta 🔄
                    </button>
                </div>
            </div>

            <footer style="text-align: center; margin-top: 40px; font-size: 12px; color: #7a7a7a; font-weight: bold; line-height: 1.5;" class="no-print pt-4 border-t border-amber-200">
                Sitio creado con fines educativos para el Programa Descubrí UNCUYO<br>
                Universidad Nacional de Cuyo.
            </footer>
        </div>
    </div>

    <script>
        const preguntas = [
            { id: 1, texto: "Estoy pendiente del qué dirán al opinar o actuar", estilo: "funcional" },
            { id: 2, texto: "Procuro convencer a otros de que tengo razón ", estilo: "normativo" },
            { id: 3, texto: "Prefiero no hablar de mis sentimientos", estilo: "analitico" },
            { id: 4, texto: "Para no responder preguntas comprometedoras, me desvío del asunto", estilo: "intuitivo" },
            { id: 5, texto: "Escucho cuidadosamente a los demás para poder comprenderlos", estilo: "funcional" },
            { id: 6, texto: "Dicen que tengo buen criterio de juicio y evaluación", estilo: "normativo" },
            { id: 7, texto: "Soy concreto, específico y preciso", estilo: "analitico" },
            { id: 8, texto: "Estoy dispuesto a cambiar mi punto de vista u opinión", estilo: "intuitivo" },
            { id: 9, texto: "Evito decir cosas que podrían incomodar a los demás", estilo: "funcional" },
            { id: 10, texto: "Encuentro fallas en lo que dicen o argumentan los demás", estilo: "normativo" },
            { id: 11, texto: "Soy incrédulo hasta que me muestran pruebas", estilo: "analitico" },
            { id: 12, texto: "Tiendo a divagar o a cambiar de tema en una conversación", estilo: "intuitivo" },
            { id: 13, texto: "Comprendo y respeto los distintos valores y creencias", estilo: "funcional" },
            { id: 14, texto: "Soy ordenado y disciplinado en mi manera de conversar", estilo: "normativo" },
            { id: 15, texto: "Fijo metas claras y realistas en una negociación", estilo: "analitico" },
            { id: 16, texto: "Busco métodos y soluciones innovadoras o diferentes", estilo: "intuitivo" },
            { id: 17, texto: "Me conformo con lo que dice o quiere la mayoría", estilo: "funcional" },
            { id: 18, texto: "Juzgo rápidamente; aun cuando no tenga todos los datos", estilo: "normativo" },
            { id: 19, texto: "Para convencer a otros, explico mis ideas con razones claras", estilo: "analitico" },
            { id: 20, texto: "Tiendo a hacer comentarios o preguntas fuera de contexto", estilo: "intuitivo" },
            { id: 21, texto: "Busco conciliar diferencias de opinión o valores", estilo: "funcional" },
            { id: 22, texto: "Soy bueno para evaluar resultados y rendimiento", estilo: "normativo" },
            { id: 23, texto: "Averiguo todo lo que puedo antes de realizar algo", estilo: "analitico" },
            { id: 24, texto: "Soy espontáneo y creativo", estilo: "intuitivo" },
            { id: 25, texto: "Uso indirectas o comentarios para distender la situación", estilo: "funcional" },
            { id: 26, texto: "Uso mi autoridad para lograr lo que considero es lo mejor", estilo: "normativo" },
            { id: 27, texto: "Procuro justificar o explicar mis errores", estilo: "analitico" },
            { id: 28, texto: "Hago bromas cuando negocio", estilo: "intuitivo" },
            { id: 29, texto: "Muestro calidez y empatía", estilo: "funcional" },
            { id: 30, texto: "Respeto y hago respetar la ética personal y profesional", estilo: "normativo" },
            { id: 31, texto: "Sintetizo e integro ideas", estilo: "analitico" },
            { id: 32, texto: "Alivio la tensión grupal con mi alegría", estilo: "intuitivo" },
            { id: 33, texto: "Tiendo a adivinar lo que quieren decir los demás", estilo: "funcional" },
            { id: 34, texto: "Quiero “ganarle” al otro en una discusión o debate", estilo: "normativo" },
            { id: 35, texto: "Me impongo al otro en una discusión o debate", estilo: "analitico" },
            { id: 36, texto: "Soy seductor para lograr lo que quiero", estilo: "intuitivo" },
            { id: 37, texto: "Elogio a las personas que se lo merecen", estilo: "funcional" },
            { id: 38, texto: "Confronto las inconsistencias o incongruencias de los demás", estilo: "normativo" },
            { id: 39, texto: "Uso la lógica en mi razonamiento", estilo: "analitico" },
            { id: 40, texto: "Soy sencillo en mi manera de hablar ", estilo: "intuitivo" },
            { id: 41, texto: "Tiendo a decir “sí” aun cuando quisiera decir “no”", estilo: "funcional" },
            { id: 42, texto: "Tengo posturas legalistas o moralistas ante situaciones que pueden presentarse", estilo: "normativo" },
            { id: 43, texto: "Me fijo en detalles, aunque sean superfluos o sin importancia", estilo: "analitico" },
            { id: 44, texto: "Cambio rápidamente de estado de ánimo o humor ", estilo: "intuitivo" },
            { id: 45, texto: "Acepto la ambigüedad o ambivalencia de otros ", estilo: "funcional" },
            { id: 46, texto: "Pido directamente lo que quiero o necesito", estilo: "normativo" },
            { id: 47, texto: "Investigo todas las posibles opciones", estilo: "analitico" },
            { id: 48, texto: "Acepto cambios sin problemas", estilo: "intuitivo" },
            { id: 49, texto: "Evito una discusión hasta donde sea posible", estilo: "funcional" },
            { id: 50, texto: "Dicen que soy criticón y difícil de complacer ", estilo: "normativo" },
            { id: 51, texto: "Valoro sobre todo la objetividad", estilo: "analitico" },
            { id: 52, texto: "Me es difícil concentrarme por mucho tiempo", estilo: "intuitivo" },
            { id: 53, texto: "Soy empático y comprensivo", estilo: "funcional" },
            { id: 54, texto: "Puedo decir ¡No! Sin dudar después", estilo: "normativo" },
            { id: 55, texto: "Logro distinguir entre los esencial y lo accesorio", estilo: "analitico" },
            { id: 56, texto: "Hablo de mis cosas en forma auténtica y sin rodeos", estilo: "intuitivo" },
            { id: 57, texto: "Procuro convencer a las personas con quienes converso", estilo: "funcional" },
            { id: 58, texto: "Evalúo lo que me dicen según mis valores personales", estilo: "normativo" },
            { id: 59, texto: "Muestro poca emoción ", estilo: "analitico" },
            { id: 60, texto: "Hablo impulsivamente", estilo: "intuitivo" },
            { id: 61, texto: "Procuro establecer una buena relación antes de tratar un tema", estilo: "funcional" },
            { id: 62, texto: "Doy mi opinión aun cuando sea impopular", estilo: "normativo" },
            { id: 63, texto: "Tiendo a analizar todo lo que me sucede", estilo: "analitico" },
            { id: 64, texto: "Me gusta enfrentarme con nuevos desafíos and problemas", estilo: "intuitivo" },
            { id: 65, texto: "Me dejo influenciar o manipular por sentimientos de culpa", estilo: "funcional" },
            { id: 66, texto: "Soy muy estricto en cuestiones morales o éticas", estilo: "normativo" },
            { id: 67, texto: "Cuando converso con alguien, busco la causa de todo", estilo: "analitico" },
            { id: 68, texto: "Cambio de idea o de parecer si alguien es muy persuasivo", estilo: "intuitivo" }
        ];

        let respuestasUsuario = {};
        let bloqueActual = 0;
        const preguntasPorBloque = 10;

        preguntas.forEach(p => respuestasUsuario[p.id] = null);

        function iniciarCuestionario() {
            document.getElementById('pantalla-registro').classList.add('hidden');
            document.getElementById('pantalla-test').classList.remove('hidden');
            renderizarBloque();
        }

        function seleccionarRespuesta(idPregunta, valor) {
            respuestasUsuario[idPregunta] = valor;
            
            [0, 1, 2, 3].forEach(val => {
                const btn = document.getElementById(`btn-${val}-${idPregunta}`);
                if (val === valor) {
                    btn.style.background = "#E49A00";
                    btn.style.color = "white";
                    btn.style.borderColor = "#E49A00";
                } else {
                    btn.style.background = "white";
                    btn.style.color = "#2d2d2d";
                    btn.style.borderColor = "#ccc";
                }
            });
        }

        function renderizarBloque() {
            const contenedor = document.getElementById('contenedor-preguntas');
            contenedor.innerHTML = '';
            
            const inicio = bloqueActual * preguntasPorBloque;
            const fin = inicio + preguntasPorBloque;
            const preguntasBloque = preguntas.slice(inicio, fin);

            preguntasBloque.forEach(p => {
                const div = document.createElement('div');
                div.className = "flex flex-col lg:flex-row justify-between items-start lg:items-center p-4 border-b border-amber-100 gap-4 bg-white/40 rounded-lg";

                const resActiva = respuestasUsuario[p.id];
                
                const style0 = resActiva === 0 ? "background: #E49A00; color: white; border-color: #E49A00;" : "background: white; color: #2d2d2d; border-color: #ccc;";
                const style1 = resActiva === 1 ? "background: #E49A00; color: white; border-color: #E49A00;" : "background: white; color: #2d2d2d; border-color: #ccc;";
                const style2 = resActiva === 2 ? "background: #E49A00; color: white; border-color: #E49A00;" : "background: white; color: #2d2d2d; border-color: #ccc;";
                const style3 = resActiva === 3 ? "background: #E49A00; color: white; border-color: #E49A00;" : "background: white; color: #2d2d2d; border-color: #ccc;";

                div.innerHTML = `
                    <div class="flex-1 text-[16px] text-gray-800 font-medium">
                        <strong><span style="color: #E49A00;">${p.id}.</span></strong> ${p.texto}
                    </div>
                    <div class="grid grid-cols-2 sm:flex gap-2 w-full lg:w-auto justify-start lg:justify-end">
                        <button type="button" id="btn-0-${p.id}" onclick="seleccionarRespuesta(${p.id}, 0)" class="px-2.5 py-1.5 font-bold rounded-lg border-2 cursor-pointer text-xs sm:text-sm transition-all" style="${style0}">0 - Nunca</button>
                        <button type="button" id="btn-1-${p.id}" onclick="seleccionarRespuesta(${p.id}, 1)" class="px-2.5 py-1.5 font-bold rounded-lg border-2 cursor-pointer text-xs sm:text-sm transition-all" style="${style1}">1 - A veces</button>
                        <button type="button" id="btn-2-${p.id}" onclick="seleccionarRespuesta(${p.id}, 2)" class="px-2.5 py-1.5 font-bold rounded-lg border-2 cursor-pointer text-xs sm:text-sm transition-all" style="${style2}">2 - Muchas veces</button>
                        <button type="button" id="btn-3-${p.id}" onclick="seleccionarRespuesta(${p.id}, 3)" class="px-2.5 py-1.5 font-bold rounded-lg border-2 cursor-pointer text-xs sm:text-sm transition-all" style="${style3}">3 - Siempre</button>
                    </div>
                `;
                contenedor.appendChild(div);
            });

            const totalBloques = Math.ceil(preguntas.length / preguntasPorBloque);
            document.getElementById('txt-progreso-bloque').innerText = `Bloque ${bloqueActual + 1} de ${totalBloques}`;
            
            const porcentaje = Math.round(((bloqueActual + 1) / totalBloques) * 100);
            document.getElementById('txt-progreso-porcentaje').innerText = `${porcentaje}% Completado`;
            document.getElementById('barra-progreso').style.width = `${porcentaje}%`;

            document.getElementById('btn-anterior').style.visibility = (bloqueActual === 0) ? 'hidden' : 'visible';
            document.getElementById('btn-siguiente').innerText = (bloqueActual === totalBloques - 1) ? 'Finalizar y Calcular 📊' : 'Siguiente →';
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function cambiarBloque(direccion) {
            const totalBloques = Math.ceil(preguntas.length / preguntasPorBloque);
            
            if (direccion === 1) {
                const inicio = bloqueActual * preguntasPorBloque;
                const fin = inicio + preguntasPorBloque;
                const preguntasBloque = preguntas.slice(inicio, fin);
                
                const sinResponder = preguntasBloque.some(p => respuestasUsuario[p.id] === null);
                if (sinResponder) {
                    alert("Por favor, responde todas las afirmaciones del bloque actual antes de continuar.");
                    return;
                }
            }

            if (direccion === 1 && bloqueActual === totalBloques - 1) {
                calcularYMostrarResultados();
            } else {
                bloqueActual += direccion;
                renderizarBloque();
            }
        }

        function calcularYMostrarResultados() {
            let puntajes = { funcional: 0, normativo: 0, analitico: 0, intuitivo: 0 };
            preguntas.forEach(p => { 
                puntajes[p.estilo] += respuestasUsuario[p.id]; 
            });

            document.getElementById('pantalla-test').classList.add('hidden');
            document.getElementById('pantalla-resultados').classList.remove('hidden');

            document.getElementById('res-metadata').innerText = `Fecha de evaluación: ${new Date().toLocaleDateString()}`;

            const cuerpo = document.getElementById('tabla-cuerpo');
            cuerpo.innerHTML = '';
            
            const mapeoEstilos = [
                { key: 'funcional', label: 'Estilo Funcional', color: '#e49a00' },
                { key: 'normativo', label: 'Estilo Normativo', color: '#c98800' },
                { key: 'analitico', label: 'Estilo Analítico', color: '#dfb00a' },
                { key: 'intuitivo', label: 'Estilo Intuitivo', color: '#e49a00' }
            ];

            mapeoEstilos.forEach(est => {
                const pto = puntajes[est.key];
                const tr = document.createElement('tr');
                tr.className = "border-b border-amber-100";
                tr.innerHTML = `
                    <td class="py-3 font-bold" style="color: ${est.color}">${est.label}</td>
                    <td class="py-3 text-center font-bold text-xl">${pto}</td>
                    <td class="py-3 text-right text-sm text-gray-500">De 0 a 51 pts</td>
                `;
                cuerpo.appendChild(tr);
            });

            const ctx = document.getElementById('graficoRadar').getContext('2d');
            new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: ['Funcional', 'Normativo', 'Analítico', 'Intuitivo'],
                    datasets: [{
                        data: [puntajes.funcional, puntajes.normativo, puntajes.analitico, puntajes.intuitivo],
                        backgroundColor: 'rgba(228, 154, 0, 0.2)',
                        borderColor: '#E49A00',
                        borderWidth: 3,
                        pointBackgroundColor: '#c98800',
                        pointBorderColor: '#fff',
                        pointRadius: 5
                    }]
                },
                options: {
                    scales: {
                        r: {
                            suggestedMin: 0,
                            suggestedMax: 51,
                            ticks: {
                                font: { family: 'Trebuchet MS' },
                                stepSize: 10
                            }
                        }
                    },
                    plugins: {
                        legend: { display: false }
                    }
                }
            });
        }
    </script>
</body>
</html>
