<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Animação de Partículas | HTML + CSS + JS</title>
    <style>
        /* Reset e Estilo Base */
        body, html {
            margin: 0;
            padding: 0;
            overflow: hidden; /* Remove barras de rolagem */
            width: 100%;
            height: 100%;
            background-color: #050510; /* Fundo escuro espacial */
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        /* Canvas ocupa toda a tela */
        #canvas-animacao {
            display: block;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }

        /* Texto de overlay (opcional, para demonstrar integração) */
        .info {
            position: absolute;
            bottom: 20px;
            left: 20px;
            color: rgba(255, 255, 255, 0.6);
            z-index: 2;
            font-size: 14px;
            letter-spacing: 2px;
            text-transform: uppercase;
            pointer-events: none; /* Permite clicar através do texto */
            text-shadow: 0 0 10px rgba(0,0,0,0.5);
        }

        .titulo {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: white;
            z-index: 2;
            text-align: center;
            pointer-events: none;
            font-weight: 300;
            text-shadow: 0 0 30px rgba(0,0,0,0.7);
        }
        
        .titulo h1 {
            font-size: 4rem;
            margin: 0;
            letter-spacing: 15px;
            animation: pulse 4s infinite alternate;
        }
        
        .titulo p {
            font-size: 1.2rem;
            opacity: 0.8;
            margin-top: 10px;
        }

        @keyframes pulse {
            0% { opacity: 0.4; text-shadow: 0 0 20px rgba(100, 150, 255, 0.3); }
            100% { opacity: 1; text-shadow: 0 0 40px rgba(100, 150, 255, 0.8); }
        }
    </style>
</head>
<body>

    <!-- Canvas onde a mágica acontece -->
    <canvas id="canvas-animacao"></canvas>

    <!-- Overlay decorativo -->
    <div class="titulo">
        <h1>PARTÍCULAS</h1>
        <p>Mova o mouse • Interaja com a rede</p>
    </div>
    <div class="info">HTML5 Canvas • JavaScript • Animação Interativa</div>

    <script>
        (function() {
            "use strict";

            // ==================== CONFIGURAÇÕES ====================
            const CONFIG = {
                NUM_PARTICULAS: 120,          // Quantidade de partículas
                DISTANCIA_CONEXAO: 150,        // Distância máxima para desenhar linhas entre partículas
                VELOCIDADE_BASE: 0.4,          // Velocidade de movimento (quanto menor, mais suave/lento)
                TAMANHO_PARTICULA: 2.5,        // Raio da partícula
                COR_PARTICULA: 'rgba(180, 220, 255, 0.9)', // Azul claro
                COR_LINHA: 'rgba(100, 180, 255, 0.25)',    // Azul para as conexões
                COR_FUNDO: '#050510',           // Cor de fundo (escuro)
                REACAO_MOUSE: true,             // Se true, partículas fogem/atraem o mouse
                FORCA_MOUSE: 35.0,              // Intensidade da repulsão/atração
                RAIO_MOUSE: 120                 // Raio de influência do mouse
            };

            // ==================== VARIÁVEIS GLOBAIS ====================
            const canvas = document.getElementById('canvas-animacao');
            const ctx = canvas.getContext('2d');
            
            let width, height;
            let particulas = [];
            let mouse = { x: null, y: null, raio: CONFIG.RAIO_MOUSE };
            let animationFrame = null;

            // ==================== CLASSE PARTÍCULA ====================
            class Particula {
                constructor(x, y) {
                    this.x = x || Math.random() * width;
                    this.y = y || Math.random() * height;
                    
                    // Velocidade aleatória (direção e intensidade)
                    this.vx = (Math.random() - 0.5) * CONFIG.VELOCIDADE_BASE * 2;
                    this.vy = (Math.random() - 0.5) * CONFIG.VELOCIDADE_BASE * 2;
                    
                    // Raio pode variar um pouco para dar profundidade
                    this.raio = CONFIG.TAMANHO_PARTICULA * (0.7 + Math.random() * 0.6);
                }

                // Atualiza posição com base nas regras do universo
                atualizar() {
                    // 1. Movimento Natural (Inércia)
                    this.x += this.vx;
                    this.y += this.vy;

                    // 2. Efeito Borda: Rebater suavemente (evita que saiam da tela)
                    if (this.x < 0 || this.x > width) {
                        this.vx *= -0.98; // Inverte direção com leve amortecimento
                        this.x = Math.max(0, Math.min(width, this.x));
                    }
                    if (this.y < 0 || this.y > height) {
                        this.vy *= -0.98;
                        this.y = Math.max(0, Math.min(height, this.y));
                    }

                    // 3. Interação com o Mouse (Repulsão)
                    if (CONFIG.REACAO_MOUSE && mouse.x != null && mouse.y != null) {
                        const dx = this.x - mouse.x;
                        const dy = this.y - mouse.y;
                        const distancia = Math.sqrt(dx * dx + dy * dy);
                        
                        if (distancia < mouse.raio) {
                            // Quanto mais perto, mais forte a repulsão
                            const forca = (mouse.raio - distancia) / mouse.raio;
                            const angulo = Math.atan2(dy, dx);
                            
                            // Empurra a partícula para longe do mouse
                            const empuxoX = Math.cos(angulo) * forca * CONFIG.FORCA_MOUSE;
                            const empuxoY = Math.sin(angulo) * forca * CONFIG.FORCA_MOUSE;
                            
                            this.vx += empuxoX * 0.08;
                            this.vy += empuxoY * 0.08;
                        }
                    }

                    // Limite de velocidade para não ficar muito caótico
                    const velMax = 2.5;
                    const velAtual = Math.sqrt(this.vx * this.vx + this.vy * this.vy);
                    if (velAtual > velMax) {
                        this.vx = (this.vx / velAtual) * velMax;
                        this.vy = (this.vy / velAtual) * velMax;
                    }
                    
                    // Atrito sutil para estabilizar o movimento
                    this.vx *= 0.998;
                    this.vy *= 0.998;
                }

                // Desenha a partícula
                desenhar() {
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, this.raio, 0, Math.PI * 2);
                    
                    // Gradiente radial para um efeito de brilho
                    const gradient = ctx.createRadialGradient(
                        this.x - 1, this.y - 1, 1,
                        this.x, this.y, this.raio * 2
                    );
                    gradient.addColorStop(0, 'rgba(255, 255, 255, 1)');
                    gradient.addColorStop(0.6, CONFIG.COR_PARTICULA);
                    gradient.addColorStop(1, 'rgba(100, 150, 255, 0)');
                    
                    ctx.fillStyle = gradient;
                    ctx.fill();
                }
            }

            // ==================== FUNÇÕES DE DESENHO ====================
            
            // Desenha as conexões (linhas) entre partículas próximas
            function desenharConexoes() {
                // Otimização: Verificar apenas pares únicos (j = i + 1)
                for (let i = 0; i < particulas.length; i++) {
                    for (let j = i + 1; j < particulas.length; j++) {
                        const p1 = particulas[i];
                        const p2 = particulas[j];
                        
                        const dx = p1.x - p2.x;
                        const dy = p1.y - p2.y;
                        const distancia = Math.sqrt(dx * dx + dy * dy);
                        
                        if (distancia < CONFIG.DISTANCIA_CONEXAO) {
                            // Opacidade da linha baseada na distância (mais perto = mais opaco)
                            const opacidade = (1 - distancia / CONFIG.DISTANCIA_CONEXAO) * 0.5;
                            
                            ctx.beginPath();
                            ctx.moveTo(p1.x, p1.y);
                            ctx.lineTo(p2.x, p2.y);
                            
                            // Estilo da linha: mais brilhante quando mais perto
                            const corLinha = `rgba(130, 200, 255, ${opacidade})`;
                            ctx.strokeStyle = corLinha;
                            ctx.lineWidth = 0.8;
                            ctx.stroke();
                        }
                    }
                }
            }

            // Conecta partículas próximas ao mouse (efeito visual especial)
            function desenharConexoesMouse() {
                if (mouse.x == null || mouse.y == null) return;
                
                for (let i = 0; i < particulas.length; i++) {
                    const p = particulas[i];
                    const dx = p.x - mouse.x;
                    const dy = p.y - mouse.y;
                    const distancia = Math.sqrt(dx * dx + dy * dy);
                    
                    if (distancia < mouse.raio) {
                        // Linha do mouse até a partícula
                        const opacidade = (1 - distancia / mouse.raio) * 0.6;
                        
                        ctx.beginPath();
                        ctx.moveTo(mouse.x, mouse.y);
                        ctx.lineTo(p.x, p.y);
                        
                        ctx.strokeStyle = `rgba(220, 240, 255, ${opacidade})`;
                        ctx.lineWidth = 1.2;
                        ctx.stroke();
                    }
                }
            }

            // Loop principal de animação
            function animar() {
                // 1. Limpar canvas com efeito de rastro (fade out)
                ctx.fillStyle = CONFIG.COR_FUNDO;
                ctx.fillRect(0, 0, width, height);
                
                // Adiciona um leve rastro para suavizar movimento (opcional)
                // ctx.fillStyle = 'rgba(5, 5, 16, 0.2)';
                // ctx.fillRect(0, 0, width, height);
                
                // 2. Atualizar posição de todas as partículas
                for (let p of particulas) {
                    p.atualizar();
                }
                
                // 3. Desenhar conexões entre partículas (camada de fundo)
                desenharConexoes();
                
                // 4. Desenhar conexões com o mouse (camada especial)
                if (CONFIG.REACAO_MOUSE) {
                    desenharConexoesMouse();
                }
                
                // 5. Desenhar as partículas por cima das linhas
                for (let p of particulas) {
                    p.desenhar();
                }
                
                // 6. Desenhar área de influência do mouse (sutil, apenas para debug visual - pode comentar)
                if (mouse.x && mouse.y) {
                    // ctx.beginPath();
                    // ctx.arc(mouse.x, mouse.y, mouse.raio, 0, Math.PI * 2);
                    // ctx.strokeStyle = 'rgba(255, 255, 255, 0.1)';
                    // ctx.lineWidth = 1;
                    // ctx.stroke();
                }
                
                // 7. Próximo frame
                animationFrame = requestAnimationFrame(animar);
            }

            // ==================== GERENCIAMENTO DE TELA ====================
            function redimensionarCanvas() {
                width = window.innerWidth;
                height = window.innerHeight;
                
                canvas.width = width;
                canvas.height = height;
                
                // Reposiciona partículas se necessário (evita que fiquem fora da nova área)
                // Apenas ajusta as que ficaram fora, as outras mantêm posição relativa
                if (particulas.length > 0) {
                    particulas.forEach(p => {
                        p.x = Math.min(width, Math.max(0, p.x));
                        p.y = Math.min(height, Math.max(0, p.y));
                    });
                }
            }

            function inicializarParticulas() {
                particulas = [];
                for (let i = 0; i < CONFIG.NUM_PARTICULAS; i++) {
                    particulas.push(new Particula());
                }
            }

            // ==================== EVENT LISTENERS ====================
            function configurarEventos() {
                // Mouse Move: Atualiza posição do mouse
                window.addEventListener('mousemove', (e) => {
                    mouse.x = e.clientX;
                    mouse.y = e.clientY;
                });

                // Mouse Leave: Remove a influência do mouse quando sai da janela
                window.addEventListener('mouseleave', () => {
                    mouse.x = null;
                    mouse.y = null;
                });

                // Touch para dispositivos móveis (básico)
                window.addEventListener('touchmove', (e) => {
                    if (e.touches.length > 0) {
                        mouse.x = e.touches[0].clientX;
                        mouse.y = e.touches[0].clientY;
                    }
                }, { passive: true });
                
                window.addEventListener('touchend', () => {
                    mouse.x = null;
                    mouse.y = null;
                });

                // Redimensionar
                window.addEventListener('resize', () => {
                    redimensionarCanvas();
                });
            }

            // ==================== INICIALIZAÇÃO ====================
            function iniciar() {
                redimensionarCanvas();
                inicializarParticulas();
                configurarEventos();
                
                // Inicia o loop de animação
                if (animationFrame) cancelAnimationFrame(animationFrame);
                animar();
                
                console.log('✨ Animação de Partículas Iniciada! Mova o mouse para interagir.');
            }

            // Tudo pronto? Iniciar!
            iniciar();

            // (Opcional) Limpeza para evitar memory leaks em SPAs
            window.addEventListener('beforeunload', () => {
                if (animationFrame) {
                    cancelAnimationFrame(animationFrame);
                }
            });

        })();
    </script>
</body>
</html>
