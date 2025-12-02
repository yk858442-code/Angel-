body {  
    background: #ffeef2;  
    font-family: Arial, sans-serif;  
    text-align: center;  
    padding: 30px;  
}  
  
.startBtn {  
    padding: 15px 30px;  
    font-size: 20px;  
    background: #ff4d6d;  
    border: none;  
    color: white;  
    border-radius: 10px;  
}  
  
.hide { display: none; }  
  
#balloons {  
    font-size: 50px;  
    margin-top: 40px;  
    animation: pop 1s ease-out forwards;  
}  
  
@keyframes pop {  
    0% { transform: scale(1); }  
    100% { transform: scale(0); opacity: 0; }  
}  
  
#cake {  
    font-size: 120px;  
    margin-top: 40px;  
    animation: fadeIn 1.5s ease-in;  
}  
  
@keyframes fadeIn {  
    from { opacity: 0; transform: scale(0); }  
    to { opacity: 1; transform: scale(1); }  
}  
  
.env {  
    font-size: 30px;  
    margin-top: 50px;  
    cursor: pointer;  
}  
  
.letterBox {  
    background: white;  
    padding: 20px;  
    border-radius: 15px;  
    margin-top: 40px;  
    animation: rise 1s ease-in forwards;  
}  
  
@keyframes rise {  
    from { opacity: 0; transform: translateY(50px); }  
    to {  
