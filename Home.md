# Bluedroid : Packages

## # Configuration
### Support

    Boolean isSupported();
    Boolean isEnabled();
    void enable(Activity activity);
    void enableVisibility(Activity activity);

## # Connection

### Controller

    void setHandler(Handler handler);
    void setObjectType(Object objectType);
    public Server getServer();
    void addClient(Client client);
    void addClient(ArrayList<Client> clients);
    Client getFirstClient();
    ArrayList<Client> getAllClients();
    void clearAllClients();
    void addRequestSend(Object request);
    void addRequestSend(ArrayList<Object> requests);
    Object getFirstRequestSend();
    ArrayList<Object> getAllRequestsSend();
    void clearAllRequestSend();
    Object getFirstRequestNotSend();
    ArrayList<Object> getAllRequestsNotSend();
    void clearAllRequestNotSend();
    RequestSimple getFirstRequestReceived();
    ArrayList<RequestSimple> getAllRequestsReceived();
    void clearAllRequestReceived();
    RequestSimple receiveRequest(Client client);
    void receiveAllRequests();
    void sendAllRequests();
    void sendRequest(Object request);
    boolean isAvailable(Client client);
    void sendRequest(RequestSimple request);
    void refreshClients();
    void clearAll();
    void removeClient(int index);

### Client

    void setHandler(Handler handler);
    void setClient(BluetoothSocket bluetoothSocket);
    void setClient(BluetoothDevice bluetoothDevice);
    BluetoothSocket getClient();
    void openConnection();
    boolean isAvailable();
    void sendData(Object object);
    Object receiveData(Object objectType);
    void closeConnection();

### Server

    void setHandler(Handler handler);
    void setServer(BluetoothServerSocket bluetoothServerSocket);
    BluetoothServerSocket getServer();
    void openConnection();
    boolean isAvailable();
    Client_Document receiveClient();
    Client_Document receiveClient(int timeout);
    void closeConnection();

### RequestGroup

    Object getObject();
    ArrayList<Client_Document> getListClients();

### RequestSimple

    Object getObject();
    Client_Document getClient();

## # Devices

### DevicesPaired

    void setHandler(Handler handler);
    BluetoothDevice getDeviceSelected();
    ArrayList<BluetoothDevice> getListDevicesPaired();
    void dialogDevicesPaired(Activity activity);
    ArrayList<BluetoothDevice> listPairedDevices();
    void unpairDevice(BluetoothDevice device);

### DevicesUnpaired

    void setHandler(Handler handler);
    BluetoothDevice getDeviceSelected();
    ArrayList<BluetoothDevice> getListDevicesUnpaired();
    void dialogDevicesUnpaired(Activity activity);
    void pairDevice(BluetoothDevice device);