<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Animated Login</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.0.1/css/all.min.css" integrity="sha512-2SwdPD6INVrV/lHTZbO2nodKhrnDdJK9/kg2XD1r9uGqPo1cUbujc+IYdlYdEErWNu69gVcYgdxlmVmzTWnetw==" crossorigin="anonymous" referrerpolicy="no-referrer">
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <body>
    <div class="container">
        <div class="circle-container" id="circleContainer"><div class="bar" style="transform: rotate(0deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(7.2deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(14.4deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(21.6deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(28.8deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(36deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(43.2deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(50.4deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(57.6deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(64.8deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(72deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(79.2deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(86.4deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(93.6deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(100.8deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(108deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(115.2deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(122.4deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(129.6deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(136.8deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(144deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(151.2deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(158.4deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(165.6deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(172.8deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(180deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(187.2deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(194.4deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(201.6deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(208.8deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(216deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(223.2deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(230.4deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(237.6deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(244.8deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(252deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(259.2deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(266.4deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(273.6deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(280.8deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(288deg) translateY(-170px);"></div><div class="bar" style="transform: rotate(295.2deg) translateY(-170px);"></div><div class="bar active" style="transform: rotate(302.4deg) translateY(-170px);"></div><div class="bar active" style="transform: rotate(309.6deg) translateY(-170px);"></div><div class="bar active" style="transform: rotate(316.8deg) translateY(-170px);"></div><div class="bar active" style="transform: rotate(324deg) translateY(-170px);"></div><div class="bar active" style="transform: rotate(331.2deg) translateY(-170px);"></div><div class="bar active" style="transform: rotate(338.4deg) translateY(-170px);"></div><div class="bar active" style="transform: rotate(345.6deg) translateY(-170px);"></div><div class="bar active" style="transform: rotate(352.8deg) translateY(-170px);"></div></div>

        <div class="login-box">
            <h2>Login</h2>

            <form id="loginForm">
                <div class="input-group">
                    <input type="email" placeholder="Email" required="">
                    <span class="input-icon"><i class="fa-solid fa-envelope" style="color: #ffffff;"></i></span>
                </div>

                <div class="input-group">
                    <input type="password" id="password" placeholder="Password" required="">
                    <span class="input-icon toggle-password" id="togglePassword"><i class="fa-solid fa-lock" style="color: #ffffff;"></i></span>
                </div>

                <div class="forgot-password">
                    <a href="#">Forgot your password ?</a>
                </div>

                <button type="submit" class="login-btn">LOGIN</button>
            </form>

            <div class="social-login">
                <p>log in with</p>
                <div class="social-icons">
                    <div class="social-icon facebook">f</div>
                    <div class="social-icon twitter">𝕏</div>
                    <div class="social-icon google">G</div>
                </div>
            </div>

            <div class="signup-link">
                <a href="#">Sign Up</a>
            </div>
        </div>
    </div>

    <script>
        const circleContainer = document.getElementById('circleContainer');
        const numBars = 50;
        let activeBars = 0;

        for (let i = 0; i < numBars; i++) {
            const bar = document.createElement('div');
            bar.className = 'bar';
            bar.style.transform = `rotate(${(360 / numBars) * i}deg) translateY(-170px)`;
            circleContainer.appendChild(bar);
        }

        function animateBars() {
            const bars = document.querySelectorAll('.bar');

            setInterval(() => {
                bars[activeBars % numBars].classList.add('active');

                if (activeBars > 8) {
                    bars[(activeBars - 8) % numBars].classList.remove('active');
                }

                activeBars++;
            }, 100);
        }

        animateBars();
    </script>


</body>
</body>
</html>
style.css
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1e2a3a 0%, #2d3e50 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow: hidden;
        }

        .container {
            position: relative;
            width: 340px;
            height: 340px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .circle-container {
            position: absolute;
            width: 100%;
            height: 100%;
            animation: rotate 20s linear infinite;
        }

        @keyframes rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .bar {
            position: absolute;
            width: 8px;
            height: 35px;
            background: #4a5f7f;
            border-radius: 4px;
            top: 0;
            left: 50%;
            transform-origin: center 170px;
            transition: background 3s ease;
        }

        .bar.active {
            background: linear-gradient(180deg, #ffa500, #ff8c00);
            box-shadow: 0 0 20px rgba(255, 165, 0, 0.8);
        }

        .login-box {
            position: relative;
            z-index: 10;
            background: rgba(30, 42, 58, 0.95);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
            width: 420px;
        }

        h2 {
            text-align: center;
            color: #ffa500;
            margin-bottom: 30px;
            font-size: 32px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .input-group {
            position: relative;
            margin-bottom: 25px;
        }

        .input-group input {
            width: 100%;
            padding: 12px 40px 12px 15px;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 25px;
            color: #fff;
            font-size: 14px;
            outline: none;
            transition: all 0.3s ease;
        }

        .input-group input:focus {
            border-color: #ffa500;
            box-shadow: 0 0 15px rgba(255, 165, 0, 0.3);
        }

        .input-group input::placeholder {
            color: rgba(255, 255, 255, 0.5);
        }

        .input-icon {
            position: absolute;
            right: 15px;
            top: 50%;
            transform: translateY(-50%);
            color: rgba(255, 255, 255, 0.5);
            font-size: 16px;
        }

        .forgot-password {
            text-align: right;
            margin-top: -15px;
            margin-bottom: 25px;
        }

        .forgot-password a {
            color: rgba(255, 255, 255, 0.6);
            text-decoration: none;
            font-size: 12px;
            transition: color 0.3s ease;
        }

        .forgot-password a:hover {
            color: #ffa500;
        }

        .login-btn {
            width: 100%;
            padding: 14px;
            background: linear-gradient(90deg, #ffa500, #ff8c00);
            border: none;
            border-radius: 25px;
            color: #fff;
            font-size: 16px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            cursor: pointer;
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
        }

        .login-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(255, 165, 0, 0.5);
        }

        .login-btn::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.3);
            transform: translate(-50%, -50%);
            transition: width 0.6s ease, height 0.6s ease;
        }

        .login-btn:active::before {
            width: 300px;
            height: 300px;
        }

        .social-login {
            margin-top: 25px;
            text-align: center;
        }

        .social-login p {
            color: rgb(234, 234, 234);
            font-size: 13px;
            margin-bottom: 15px;
        }

        .social-icons {
            display: flex;
            justify-content: center;
            gap: 15px;
        }

        .social-icon {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 18px;
            color: #ffffff;
        }

        .social-icon.facebook {
            background: #3b5998;
        }

        .social-icon.twitter {
            background: #000;
        }

        .social-icon.google {
            background: #d01b0a;
        }

        .social-icon:hover {
            transform: translateY(-5px) scale(1.1);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.3);
        }

        .signup-link {
            text-align: center;
            margin-top: 25px;
        }

        .signup-link a {
            color: #ffa500;
            text-decoration: none;
            font-size: 14px;
            font-weight: 600;
            transition: color 0.3s ease;
        }

        .signup-link a:hover {
            color: #ff8c00;
            text-decoration: underline;
        }

        .toggle-password {
            cursor: pointer;
        }   
