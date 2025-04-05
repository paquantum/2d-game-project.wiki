# 프로젝트 소개
- 해당 프로젝트는 게임 서버 개발을 주요 목적으로 합니다.
- 클라이언트는 서버와 통신하고 동작을 보여주기 위해 Unity 엔진을 사용했습니다.
- 프로젝트는 2D Top down MMORPG 장르의 게임으로 '바람의 나라' 일부를 벤치마킹 했습니다.
- Windows IOCP 서버로 연결은 TCP/IP, 직렬화 도구는 Flatbuffers를 사용했습니다.
***

<br/>

# Sever
## 학습
### 1. 멀티쓰레드 프로그래밍
- 원자적 연산을 위해 atomic과 compare_exchange_strong() 함수 등 학습.
- 쓰레드 마다 자신의 저장소로 사용할 수 있는 Thread Local Storage 학습.
- ThreadManager 클래스로 TLS 초기화 및 콜백 함수를 받아서 실행 학습.
- 읽기와 쓰기 작업에 따라 적용할 수 있도록 Reader-Writer Lock을 SpinLock 방식으로 구현하고 RAII를 사용한 Lock 클래스 구현 학습.

### 2. 메모리 관리
- 특정 객체가 참조되고 있음에도, 삭제하면서 발생하는 문제를 관리하기 위한 Reference Counting 개념 학습.
- 스마트 포인터 학습.
- 기본 new, delete 연산자 대신에 커스터마이징한 Allocator를 사용하는 방식을 학습.
- 메모리를 삭제하고 접근도 막음으로써 오염된 메모리에 접근을 차단하는 것으로, 개발 단계에서 유용한 Stomp 방식 Allocator을 학습.
- STL에서도 마찬가지로 new, delete 대신에 사용하도록 STL Allocator 학습.
- 메모리 풀과 오브젝트 풀 학습.

### 3. 네트워크 프로그래밍
- 소켓 프로그래밍 기본 학습.
- TCP와 UDP의 특징 및 연결 학습.
- 다양한 소켓 옵션에 대한 학습.
- ::ioctlsocket() 함수를 사용한 논블로킹 소켓 학습.
- 다양한 소켓 모델 학습.(select, WSAEventSelect, Overlapped(이벤트/콜백), Completion Port)


<br/>

## 1. 구현 소개


<br/>

## 2. 코드 소스 일부 소개


***

<br/>

# Client
## 1. 구현 소개
### UI
- 회원가입 및 로그인
- 캐릭터 생성 및 캐릭터 선택
- 인벤토리 화면 및 캐릭터 정보
- 채팅
- NPC와 상호작용
- 다른 플레이어 정보
- 거래

<br/>

### 기능
- 타일맵을 사용해서 맵 제작
- 캐릭터 이동 및 애니메이션 기능
- NPC에게 물건을 사고 파는 기능
- 다른 플레이어 생성 및 이동 애니메이션 기능
- 다른 플레이어 클릭 이벤트 기능(정보 보기, 거래 요청 버튼 등)
- 인벤토리, 거래, NPC 상호작용에 사용되는 아이템 리스트 등을 생성 및 선택하는 기능
- 선택 시, UX를 위해 선택 된 오브젝트 색상 변경 기능

<br/>

## 2. 소스 코드 일부 소개
### NetworkManager
```
private void OnReceiveData(IAsyncResult ar)
{
    int bytesRead = stream.EndRead(ar);
    if (bytesRead <= 0) return;

    byte[] receivedData = new byte[bytesRead];
    Buffer.BlockCopy(receiveBuffer, 0, receivedData, 0, bytesRead);

    PacketHandler.HandlePacket(receivedData);
    stream.BeginRead(receiveBuffer, 0, receiveBuffer.Length, new AsyncCallback(OnReceiveData), null);
}

public void SendPacket(FlatBufferBuilder builder, short pktId)
{
    ...

    byte[] packetData = builder.SizedByteArray();
    // 패킷 헤더 생성
    PacketHeader header;
    header.size = (short)(Marshal.SizeOf(typeof(PacketHeader)) + packetData.Length);
    header.id = pktId;

    // 패킷 직렬화
    byte[] headerBytes = Serialize(header);
    byte[] finalPacket = new byte[headerBytes.Length + packetData.Length];

    Buffer.BlockCopy(headerBytes, 0, finalPacket, 0, headerBytes.Length);
    Buffer.BlockCopy(packetData, 0, finalPacket, headerBytes.Length, packetData.Length);

    try
    {
        stream.Write(finalPacket, 0, finalPacket.Length);
    }
    catch (Exception ex)
    {
        Debug.LogError($"패킷 전송 실패: {ex.Message}");
    }
}
```
- 서버와 네트워크 연결을 위한 클래스 일부 내용
- 비동기 읽기를 사용하기 위해 NetworkStream 클래스 사용
- 받은 패킷을 처리하기 위해 전용 클래스 PacketHandler 함수 호출
- SendPacket()은 패킷을 서버로 보내는 역할
- 패킷 ID와 크기를 알 수 있도록 구조체로 정의된 PacketHeader를 버퍼에 넣음

<br/>

### PacketHandler
```
// 패킷 헤더 구조체 정의
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct PacketHeader
{
    public short size; // 패킷 전체 크기
    public short id;   // 패킷 ID
}

public enum PKT_ID : short
{
    PKT_C_REGISTER = 1000, // C -> S
    PKT_S_TRADE_INVITATION = 1021
    ...
}

public class PacketHandler
{
    private static Dictionary<PKT_ID, Func<byte[], bool>> packetHandlers = new Dictionary<PKT_ID, Func<byte[], bool>>();

    public static void Init()
    {
        packetHandlers.Add(0, PacketHandler.Handle_INVALID);
        packetHandlers.Add(PKT_ID.PKT_S_REGISTER, PacketHandler.Handle_S_REGISTER);
        packetHandlers.Add(PKT_ID.PKT_S_TRADE_INVITATION, PacketHandler.Handle_S_TRADE_INVITATION);
        ...
    }

    public static bool Handle_INVALID(byte[] data)
    {
        Debug.Log("잘못된 패킷 번호입니다");
        return false;
    }

    public static bool Handle_S_REGISTER(byte[] data)
    {
        ByteBuffer bb = new ByteBuffer(data);
        S_REGISTER sRegister = S_REGISTER.GetRootAsS_REGISTER(bb);
        bool response = sRegister.Success;
        string msg = sRegister.Message;

        GameManager.Instance.RegisterProcess(msg, response);

        return true;
    }

    // 패킷 받는 역할
    public static bool HandlePacket(byte[] data)
    {
        PacketHeader header = Deserialize<PacketHeader>(data);
        int headerSize = Marshal.SizeOf<PacketHeader>();
        byte[] payload = new byte[data.Length - headerSize];
        Buffer.BlockCopy(data, headerSize, payload, 0, payload.Length);
        
        if (!packetHandlers.TryGetValue((PKT_ID)header.id, out Func<byte[], bool> handler))
        {
            Debug.LogWarning("알 수 없는 패킷 ID: " + header.id);
            handler = Handle_INVALID; // 기본 핸들러 실행
        }

        return handler.Invoke(payload);
    }
```
- 서버로부터 받은 패킷을 처리하는 클래스로 Init() 함수에서 Dictionary 자료구조에 패킷ID와 실행할 함수 저장
- 입력 받은 데이터는 NetworkManager에서 해당 클래스의 HandlePacket으로 데이터를 전달
- 헤더를 분석해서 헤더를 제외한 데이터를 payload에 담고 헤더에서 패킷ID를 통해 처리하는 함수 호출
- 만약, 패킷이 회원가입 하는 PKT_S_REGISTER라면 Handle_S_REGISTER() 함수 호출
- 서버와 통신은 Flatbuffers를 사용

<br/>

### ItemData - 아이템 관리
```
public enum ItemType
{
    Weapon,     // 무기
    Armor,      // 방어구
    Consumable, // 소비 아이템 (예: 물약)
    Accessory,  // 악세서리
    general,    // 일반
}

[CreateAssetMenu(fileName = "ItemData", menuName = "Scriptable Objects/ItemData")]
public class ItemData : ScriptableObject
{
    [Header("기본 정보")]
    public int itemId;             // 아이템 고유 ID (데이터베이스와 연동할 경우)
    public string itemName;        // 아이템 이름
    public ItemType type;          // 아이템 종류

    [Header("설명")]
    [TextArea]
    public string description;     // 아이템 설명

    [Header("능력치/효과")]
    public int atk;                // 공격력 (무기일 경우)
    public int def;                // 방어력 (방어구일 경우)
    public int healRecovery;       // 회복량 (소비 아이템, 예: 물약)

    [Header("가격")]
    public int price;              // 아이템 가격

    [Header("UI")]
    public Sprite icon;            // UI에 표시할 아이콘 (옵션)
}
```
- 아이템은 테스트를 위해 몇개만 추가할 것이므로, ScriptableObject를 상속 받아 Resources 폴더에서 관리

<br/>

### GameManager
```
private static readonly Queue<Action> executionQueue = new Queue<Action>();

private void Awake()
{
    if (Instance == null)
    {
        Instance = this;
        DontDestroyOnLoad(gameObject);
    }
    else
    {
        Destroy(gameObject);
    }
}

private void Update()
{
    while (true)
    {
        Action action = null;
        lock (executionQueue)
        {
            if (executionQueue.Count > 0)
                action = executionQueue.Dequeue();
            else
                break;
        }
        try
        {
            action?.Invoke();
        }
        catch (Exception ex)
        {
            Debug.LogError("메인 스레드 작업 실행 중 오류 발생: " + ex);
        }
    }
}

public static void Enqueue(Action action)
{
    if (action == null)
        return;

    lock (executionQueue)
    {
        executionQueue.Enqueue(action);
    }
}
```
- GameManager는 메인 스레드에서 필요한 작업을 실행할 수 있도록 작업 큐 생성
- 다른 클래스에서 UI 변경 작업 등 요청

<br/>

### ItemSlotUI
```
public class ItemSlotUI : MonoBehaviour, IPointerClickHandler
{
    public int itemId;
    public int quantity;
    public TextMeshProUGUI itemNameText;

    // 클릭 이벤트를 알리기 위한 델리게이트
    public System.Action<int> OnItemClicked;
    public System.Action<int, int> OnItemIdQuantityClicked;

    // 프리팹을 초기화할 때 호출하는 함수
    public void Setup(ItemData itemData, int quantity, int price)
    {
        ...
    }

    // IPointerClickHandler 인터페이스 구현 – 마우스 클릭 감지
    public void OnPointerClick(PointerEventData eventData)
    {
        OnItemClicked?.Invoke(itemId);
        OnItemIdQuantityClicked?.Invoke(itemId, quantity);
    }
}
```
- 아이템 프리팹을 생성할 때 프리팹에 포함된 스크립트로써, 클릭 감지를 위해 IPointerClickHandler를 상속받고 OnPointerClick() 함수 정의

<br/>

### 서버로 패킷 보내는 함수 예시
```
private void OnTradeButtonClicked()
{
    // 상대방에게 거래 요청 응답 보내기...
    FlatBufferBuilder builder = new FlatBufferBuilder(1024);
    C_TRADE_REQUEST.StartC_TRADE_REQUEST(builder);
    C_TRADE_REQUEST.AddSenderId(builder, GameManager.Instance.currentPlayer.objectId);
    C_TRADE_REQUEST.AddReceiverId(builder, otherPlayerObjectId);
    var cTradeRequestPacket = C_TRADE_REQUEST.EndC_TRADE_REQUEST(builder);
    builder.Finish(cTradeRequestPacket.Value);
    
    PacketHandler.SendPacket(builder, (short)PKT_ID.PKT_C_TRADE_REQUEST);
}
```
- 플레이어가 특정 행동을 하면 그에 맞는 패킷을 생성해서 서버로 패킷 전송