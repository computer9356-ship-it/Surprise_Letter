
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #ffd6e7, #fceaff);
    font-family: Arial, sans-serif;
    overflow: hidden;
}

.container {
    text-align: center;
}

h2 {
    color: #d85b91;
}

.envelope {
    position: relative;
    width: 260px;
    height: 170px;
    background: #ff8fba;
    margin: 80px auto 25px;
    cursor: pointer;
    border-radius: 8px;
    box-shadow: 0 10px 25px #d77b9b55;
}

.envelope::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    border-left: 130px solid transparent;
    border-right: 130px solid transparent;
    border-top: 100px solid #ffb4d0;
    transform-origin: top;
    transition: transform 0.6s;
    z-index: 3;
}

.envelope::after {
    content: "💗";
    position: absolute;
    top: 65px;
    left: 110px;
    font-size: 35px;
    z-index: 4;
    transition: opacity 0.3s;
}

.letter {
    position: absolute;
    width: 225px;
    height: 145px;
    background: white;
    top: 10px;
    left: 17px;
    padding: 20px 10px;
    border-radius: 8px;
    transition: transform 0.8s;
    z-index: 2;
    color: #d85b91;
}

.envelope.open::before {
    transform: rotateX(180deg);
    z-index: 1;
}

.envelope.open::after {
    opacity: 0;
}

.envelope.open .letter {
    transform: translateY(-115px);
}

button {
    background: #ed79a8;
    color: white;
    border: none;
    padding: 13px 25px;
    border-radius: 25px;
    font-size: 16px;
    cursor: pointer;
}

.message {
    display: none;
    background: white;
    padding: 30px 20px;
    border-radius: 20px;
    max-width: 310px;
    margin: auto;
    box-shadow: 0 8px 25px #d77b9b55;
    color: #d85b91;
    animation: appear 1s;
}

.message p {
    line-height: 1.8;
    font-size: 18px;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(20px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.heart {
    position: absolute;
    bottom: -30px;
    animation: float 6s linear infinite;
    pointer-events: none;
}

@keyframes float {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}
