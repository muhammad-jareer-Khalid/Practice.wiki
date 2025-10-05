<!DOCTYPE html>
<html>

<head>

                <title>Practice</title>
                <style>
.cart {
        background-color: rgb(255, 230, 0);
        color: black;
        border: none;
        border-radius: 10px;
        padding-top: 8px;
        padding-bottom: 8px;
        padding-left: 20px;
        padding-right: 20px;
        cursor: pointer;
        font-size: 13px;
        transition: opacity 0.2s; 
        vertical-align: top; 
}
.cart:hover {
        opacity: 0.8;
}
.cart:active {
        opacity: 0.6;}

.join {
        background-color: rgb(255, 255, 255);
        color: rgba(0, 68, 255, 0.904);
        border: solid;
        border-width: 1px;
        border-radius: 3px;
        padding-top: 8px;
        padding-bottom: 8px;
        padding-left: 15px;
        padding-right: 15px;
        cursor: pointer;
        font-size: 13px;
        transition: background-color 0.2s, color 0.2s;
        vertical-align: top;   
}
.join:hover {
        background-color: rgba(0, 68, 255, 0.904);
        color: white;
}
.join:active {
        opacity: 0.6;}
.buy {
        background-color:rgba(255, 174, 0, 0.966);
        color: black;
        border: none;
        border-radius: 10px;
        padding-top: 8px;
        padding-bottom: 8px;
        padding-left: 20px;
        padding-right: 20px;
        cursor: pointer;
        font-size: 13px;
        vertical-align: top;  
}
.tweet {
        background-color: rgba(58, 123, 243, 0.959);
        color: white;
        border: none;
        padding-top: 8px;
        padding-bottom: 8px;
        padding-left: 15px;
        padding-right: 15px;
        border-radius: 18px;
        cursor: pointer;
        font-weight: bold;
        font-size: 13px;
        transition: 0.1s box-shadow;
        vertical-align: top;   
        }

.tweet:hover {
        box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.2);
}
.amazon:hover {
        color: red; 
}
.pagination {
  display: flex;
  align-items: center;
  gap: 10px;
}

.back-btn {
  background-color: white;
  border: 2px solid #999;
  border-radius: 5px;
  padding: 8px 16px;
  cursor: pointer;
  font-size: 16px;
}

.back-btn:hover {
  background-color: #f0f0f0;
}

.page-number {
  color: purple;
  text-decoration: underline;
  text-decoration-thickness: 2px;
  font-size: 18px;
  padding: 0 5px;
}

.page-number:hover {
  font-weight: bold;
  text-decoration: underline;
}
.balance {
  font-size: 24px;
  font-weight: bold;
}
.usd {
  color: grey;
  font-size: 14px;
  font-weight: normal;
}
.profit {
  color: green;
  font-size: 14px;
}
.loss {
  color: red;
  font-size: 14px;
}
</style>

</head>

<body>
                
<a href="https://www.amazon.com/" target="_blank" class="amazon">Back to Amazon</a>
<p>Nike Black Running Shoes</p>
<p>$39 - in stock.</p>
<p>Free delivery tomorrow.</p>
<button class="cart">Add to Cart</button>
<button class="buy">Buy Now</button>
<button class="join">Join</button>
<button class="tweet">TWEET</button>

<p class="balance">1,049.61 <span class="usd">USD</span></p>
<p class="profit">+18.05 (1.75%) today</p>
<p>After hours 1,048.00 <span class="loss">-1.61 (0.15%)</span></p>

<br><br>
 <div class="pagination">
    <body>
    <button class="back-btn">Back</button>
    <a href="#" class="page-number">1</a>
    <a href="#" class="page-number">2</a>
    <a href="#" class="page-number">3</a>
    <a href="#" class="page-number">4</a>
    <a href="#" class="page-number">5</a>
    <button class="nav-btn">Next</button>
    </body>
  </div>

</body>

</html>


