using UnityEngine;
using UnityEngine.UI;
using System.Collections.Generic;
using System.Linq;

public class ESPSystem : MonoBehaviour
{
    [Header("Configurações de UI")]
    public GameObject buttonPanel;
    public Text infoText;
    public Color espBoxColor = Color.green;
    public Color espLineColor = Color.cyan;
    public float lineWidth = 0.1f;
    
    [Header("Configurações de Detecção")]
    public string[] targetTags = { "Player", "Person" };
    public float updateInterval = 0.1f;
    
    // Referências internas
    private Dictionary<Transform, LineRenderer> activeLines = new Dictionary<Transform, LineRenderer>();
    private Dictionary<Transform, GameObject> activeBoxes = new Dictionary<Transform, GameObject>();
    private bool espBoxActive = false;
    private bool espLineActive = false;
    private float nextUpdateTime = 0f;
    private Transform localPlayer;
    
    void Start()
    {
        // Criar UI automaticamente se não estiver configurada
        if (buttonPanel == null)
            CreateUIPanel();
        
        // Encontrar o player local (assume que é o objeto com tag "Player" e componente PlayerController)
        FindLocalPlayer();
        
        // Iniciar atualizações periódicas
        nextUpdateTime = Time.time;
    }
    
    void Update()
    {
        // Atualização periódica para performance
        if (Time.time >= nextUpdateTime)
        {
            nextUpdateTime = Time.time + updateInterval;
            
            if (espBoxActive)
                UpdateESPBoxes();
            
            if (espLineActive && localPlayer != null)
                UpdateESPLines();
            
            UpdateInfoText();
        }
    }
    
    void FindLocalPlayer()
    {
        // Tenta encontrar o player local (você pode personalizar essa lógica)
        GameObject[] players = GameObject.FindGameObjectsWithTag("Player");
        foreach (GameObject player in players)
        {
            // Verifica se é o player local (ex: tem câmera, é controlável, etc)
            if (player.GetComponent<Camera>() != null || 
                player.GetComponent<CharacterController>() != null ||
                player.CompareTag("Player"))
            {
                localPlayer = player.transform;
                break;
            }
        }
        
        // Fallback: se não encontrou, usa o primeiro Player
        if (localPlayer == null && players.Length > 0)
            localPlayer = players[0].transform;
    }
    
    void CreateUIPanel()
    {
        // Criar Canvas
        GameObject canvasGO = new GameObject("ESP_Canvas");
        Canvas canvas = canvasGO.AddComponent<Canvas>();
        canvas.renderMode = RenderMode.ScreenSpaceOverlay;
        canvasGO.AddComponent<CanvasScaler>();
        canvasGO.AddComponent<GraphicRaycaster>();
        
        // Criar Panel principal
        buttonPanel = new GameObject("ButtonPanel");
        buttonPanel.transform.SetParent(canvasGO.transform);
        RectTransform panelRect = buttonPanel.AddComponent<RectTransform>();
        panelRect.anchorMin = new Vector2(0, 1);
        panelRect.anchorMax = new Vector2(1, 1);
        panelRect.pivot = new Vector2(0.5f, 1);
        panelRect.sizeDelta = new Vector2(0, 80);
        panelRect.anchoredPosition = new Vector2(0, 0);
        
        // Adicionar Image para fundo
        Image panelBg = buttonPanel.AddComponent<Image>();
        panelBg.color = new Color(0.1f, 0.1f, 0.15f, 0.95f);
        
        // Criar container para botões
        GameObject buttonContainer = new GameObject("ButtonContainer");
        buttonContainer.transform.SetParent(buttonPanel.transform);
        RectTransform containerRect = buttonContainer.AddComponent<RectTransform>();
        containerRect.anchorMin = Vector2.zero;
        containerRect.anchorMax = Vector2.one;
        containerRect.offsetMin = new Vector2(20, 10);
        containerRect.offsetMax = new Vector2(-20, -10);
        
        // Botão ESP BOX
        CreateStyledButton("ESPBoxButton", "ESP BOX", new Vector2(0, 0.5f), new Vector2(0.3f, 0.7f), 
            ColorPalette.Primary, () => ToggleESPBox());
        
        // Botão ESP LINE
        CreateStyledButton("ESPLineButton", "ESP LINE", new Vector2(0.35f, 0.5f), new Vector2(0.65f, 0.7f),
            ColorPalette.Secondary, () => ToggleESPLine());
        
        // Texto de informação
        GameObject infoGO = new GameObject("InfoText");
        infoGO.transform.SetParent(canvasGO.transform);
        RectTransform textRect = infoGO.AddComponent<RectTransform>();
        textRect.anchorMin = new Vector2(0, 0);
        textRect.anchorMax = new Vector2(1, 0);
        textRect.pivot = new Vector2(0.5f, 0);
        textRect.sizeDelta = new Vector2(0, 60);
        textRect.anchoredPosition = new Vector2(0, 20);
        
        infoText = infoGO.AddComponent<Text>();
        infoText.font = Resources.GetBuiltinResource<Font>("Arial.ttf");
        infoText.fontSize = 16;
        infoText.color = Color.white;
        infoText.alignment = TextAnchor.MiddleCenter;
        infoText.text = "Sistema ESP Aguardando...";
        
        // Adicionar sombra ao texto
        Shadow shadow = infoGO.AddComponent<Shadow>();
        shadow.effectColor = Color.black;
        shadow.effectDistance = new Vector2(1, -1);
        
        void CreateStyledButton(string name, string buttonText, Vector2 anchorMin, Vector2 anchorMax, 
            Color color, UnityEngine.Events.UnityAction onClick)
        {
            GameObject btnGO = new GameObject(name);
            btnGO.transform.SetParent(buttonContainer.transform);
            RectTransform btnRect = btnGO.AddComponent<RectTransform>();
            btnRect.anchorMin = anchorMin;
            btnRect.anchorMax = anchorMax;
            btnRect.offsetMin = Vector2.zero;
            btnRect.offsetMax = Vector2.zero;
            
            Image btnImage = btnGO.AddComponent<Image>();
            btnImage.color = color;
            
            Button btn = btnGO.AddComponent<Button>();
            
            // Configurar cores do botão
            ColorBlock colors = btn.colors;
            colors.normalColor = color;
            colors.highlightedColor = Color.Lerp(color, Color.white, 0.2f);
            colors.pressedColor = Color.Lerp(color, Color.black, 0.3f);
            colors.selectedColor = color;
            btn.colors = colors;
            
            // Texto do botão
            GameObject textGO = new GameObject("Text");
            textGO.transform.SetParent(btnGO.transform);
            Text txt = textGO.AddComponent<Text>();
            txt.text = buttonText;
            txt.font = Resources.GetBuiltinResource<Font>("Arial.ttf");
            txt.fontSize = 18;
            txt.fontStyle = FontStyle.Bold;
            txt.alignment = TextAnchor.MiddleCenter;
            txt.color = Color.white;
            
            RectTransform txtRect = textGO.GetComponent<RectTransform>();
            txtRect.anchorMin = Vector2.zero;
            txtRect.anchorMax = Vector2.one;
            txtRect.offsetMin = Vector2.zero;
            txtRect.offsetMax = Vector2.zero;
            
            btn.onClick.AddListener(onClick);
        }
    }
    
    void ToggleESPBox()
    {
        espBoxActive = !espBoxActive;
        
        if (!espBoxActive)
        {
            // Remover todas as bounding boxes
            foreach (var box in activeBoxes.Values)
            {
                if (box != null) Destroy(box);
            }
            activeBoxes.Clear();
        }
    }
    
    void ToggleESPLine()
    {
        espLineActive = !espLineActive;
        
        if (!espLineActive)
        {
            // Remover todas as linhas
            foreach (var line in activeLines.Values)
            {
                if (line != null) Destroy(line.gameObject);
            }
            activeLines.Clear();
        }
    }
    
    void UpdateESPBoxes()
    {
        // Encontrar todos os targets
        List<Transform> currentTargets = new List<Transform>();
        foreach (string tag in targetTags)
        {
            GameObject[] targets = GameObject.FindGameObjectsWithTag(tag);
            foreach (GameObject target in targets)
            {
                if (target.transform != localPlayer)
                    currentTargets.Add(target.transform);
            }
        }
        
        // Remover boxes de alvos que não existem mais
        List<Transform> toRemove = new List<Transform>();
        foreach (var target in activeBoxes.Keys)
        {
            if (target == null || !currentTargets.Contains(target))
                toRemove.Add(target);
        }
        
        foreach (var target in toRemove)
        {
            if (activeBoxes[target] != null)
                Destroy(activeBoxes[target]);
            activeBoxes.Remove(target);
        }
        
        // Criar/atualizar boxes para alvos atuais
        foreach (Transform target in currentTargets)
        {
            if (!activeBoxes.ContainsKey(target))
            {
                GameObject box = CreateBoundingBox(target);
                activeBoxes[target] = box;
            }
            else
            {
                UpdateBoundingBox(activeBoxes[target], target);
            }
        }
    }
    
    GameObject CreateBoundingBox(Transform target)
    {
        GameObject boxGO = new GameObject($"BoundingBox_{target.name}");
        boxGO.transform.SetParent(target);
        
        // Estimar tamanho do personagem (ajuste conforme necessário)
        Renderer renderer = target.GetComponent<Renderer>();
        Bounds bounds;
        
        if (renderer != null)
        {
            bounds = renderer.bounds;
        }
        else
        {
            // Tamanho padrão se não tiver renderer
            bounds = new Bounds(Vector3.zero, new Vector3(0.8f, 1.8f, 0.8f));
        }
        
        Vector3 boxSize = bounds.size;
        Vector3 boxCenter = bounds.center - target.position;
        
        // Criar 12 linhas para a bounding box
        Vector3[] corners = new Vector3[8];
        corners[0] = boxCenter + new Vector3(-boxSize.x/2, -boxSize.y/2, -boxSize.z/2);
        corners[1] = boxCenter + new Vector3( boxSize.x/2, -boxSize.y/2, -boxSize.z/2);
        corners[2] = boxCenter + new Vector3( boxSize.x/2, -boxSize.y/2,  boxSize.z/2);
        corners[3] = boxCenter + new Vector3(-boxSize.x/2, -boxSize.y/2,  boxSize.z/2);
        corners[4] = boxCenter + new Vector3(-boxSize.x/2,  boxSize.y/2, -boxSize.z/2);
        corners[5] = boxCenter + new Vector3( boxSize.x/2,  boxSize.y/2, -boxSize.z/2);
        corners[6] = boxCenter + new Vector3( boxSize.x/2,  boxSize.y/2,  boxSize.z/2);
        corners[7] = boxCenter + new Vector3(-boxSize.x/2,  boxSize.y/2,  boxSize.z/2);
        
        int[,] edges = new int[,] {
            {0,1}, {1,2}, {2,3}, {3,0}, // bottom
            {4,5}, {5,6}, {6,7}, {7,4}, // top
            {0,4}, {1,5}, {2,6}, {3,7}  // vertical
        };
        
        for (int i = 0; i < edges.GetLength(0); i++)
        {
            GameObject lineGO = new GameObject($"Line_{i}");
            lineGO.transform.SetParent(boxGO.transform);
            LineRenderer line = lineGO.AddComponent<LineRenderer>();
            line.positionCount = 2;
            line.SetPosition(0, corners[edges[i,0]]);
            line.SetPosition(1, corners[edges[i,1]]);
            line.startWidth = 0.03f;
            line.endWidth = 0.03f;
            line.material = new Material(Shader.Find("Sprites/Default"));
            line.startColor = espBoxColor;
            line.endColor = espBoxColor;
            line.useWorldSpace = false;
        }
        
        return boxGO;
    }
    
    void UpdateBoundingBox(GameObject boxGO, Transform target)
    {
        // Recalcular bounds se necessário
        Renderer renderer = target.GetComponent<Renderer>();
        if (renderer != null)
        {
            Bounds bounds = renderer.bounds;
            Vector3 boxCenter = bounds.center - target.position;
            Vector3 boxSize = bounds.size;
            
            LineRenderer[] lines = boxGO.GetComponentsInChildren<LineRenderer>();
            if (lines.Length == 12)
            {
                Vector3[] corners = new Vector3[8];
                corners[0] = boxCenter + new Vector3(-boxSize.x/2, -boxSize.y/2, -boxSize.z/2);
                corners[1] = boxCenter + new Vector3( boxSize.x/2, -boxSize.y/2, -boxSize.z/2);
                corners[2] = boxCenter + new Vector3( boxSize.x/2, -boxSize.y/2,  boxSize.z/2);
                corners[3] = boxCenter + new Vector3(-boxSize.x/2, -boxSize.y/2,  boxSize.z/2);
                corners[4] = boxCenter + new Vector3(-boxSize.x/2,  boxSize.y/2, -boxSize.z/2);
                corners[5] = boxCenter + new Vector3( boxSize.x/2,  boxSize.y/2, -boxSize.z/2);
                corners[6] = boxCenter + new Vector3( boxSize.x/2,  boxSize.y/2,  boxSize.z/2);
                corners[7] = boxCenter + new Vector3(-boxSize.x/2,  boxSize.y/2,  boxSize.z/2);
                
                int[,] edges = new int[,] {
                    {0,1}, {1,2}, {2,3}, {3,0},
                    {4,5}, {5,6}, {6,7}, {7,4},
                    {0,4}, {1,5}, {2,6}, {3,7}
                };
                
                for (int i = 0; i < 12; i++)
                {
                    lines[i].SetPosition(0, corners[edges[i,0]]);
                    lines[i].SetPosition(1, corners[edges[i,1]]);
                }
            }
        }
    }
    
    void UpdateESPLines()
    {
        // Encontrar todos os targets
        List<Transform> targets = new List<Transform>();
        foreach (string tag in targetTags)
        {
            GameObject[] objs = GameObject.FindGameObjectsWithTag(tag);
            foreach (GameObject obj in objs)
            {
                if (obj.transform != localPlayer)
                    targets.Add(obj.transform);
            }
        }
        
        // Remover linhas de alvos que não existem mais
        List<Transform> toRemove = new List<Transform>();
        foreach (var target in activeLines.Keys)
        {
            if (target == null || !targets.Contains(target))
                toRemove.Add(target);
        }
        
        foreach (var target in toRemove)
        {
            if (activeLines[target] != null)
                Destroy(activeLines[target].gameObject);
            activeLines.Remove(target);
        }
        
        // Criar/atualizar linhas
        foreach (Transform target in targets)
        {
            if (!activeLines.ContainsKey(target))
            {
                GameObject lineGO = new GameObject($"LineTo_{target.name}");
                LineRenderer line = lineGO.AddComponent<LineRenderer>();
                line.positionCount = 2;
                line.startWidth = lineWidth;
                line.endWidth = lineWidth;
                line.material = new Material(Shader.Find("Sprites/Default"));
                line.startColor = espLineColor;
                line.endColor = espLineColor;
                activeLines[target] = line;
            }
            
            // Atualizar posições da linha
            Vector3 startPoint = localPlayer.position + Vector3.up * 1f; // Ponto do corpo
            Vector3 endPoint = target.position + Vector3.up * 1f;
            
            activeLines[target].SetPosition(0, startPoint);
            activeLines[target].SetPosition(1, endPoint);
        }
    }
    
    void UpdateInfoText()
    {
        int detectedCount = 0;
        foreach (string tag in targetTags)
        {
            detectedCount += GameObject.FindGameObjectsWithTag(tag).Length;
        }
        
        // Subtrair o player local
        detectedCount = Mathf.Max(0, detectedCount - 1);
        
        string espStatus = "";
        if (espBoxActive) espStatus += "📦 ESP BOX ATIVO | ";
        if (espLineActive) espStatus += "📏 ESP LINE ATIVO | ";
        if (!espBoxActive && !espLineActive) espStatus = "⚪ Todos ESPs desativados | ";
        
        infoText.text = $"{espStatus}👥 Pessoas detectadas: {detectedCount}\n" +
                        $"🎮 Player Local: {(localPlayer != null ? localPlayer.name : "Não encontrado")}";
    }
}

// Paleta de cores
public static class ColorPalette
{
    public static readonly Color Primary = new Color(0.2f, 0.6f, 0.9f, 1f);     // Azul
    public static readonly Color Secondary = new Color(0.1f, 0.8f, 0.5f, 1f);   // Verde
    public static readonly Color Danger = new Color(0.9f, 0.3f, 0.3f, 1f);      // Vermelho
    public static readonly Color Warning = new Color(1f, 0.7f, 0.2f, 1f);        // Laranja
}
