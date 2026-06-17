# Calculator
Simple calculator! It supports:  Basic operations — add, subtract, multiply, divide AC — clears everything +/− — toggles positive/negative % — converts to percentage Expression display — shows your current operation at the top
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Calculator</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    body { min-height: 100vh; display: flex; align-items: center; justify-content: center; background: #f1efe8; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; }
    .calc { background: #ffffff; border: 0.5px solid rgba(0,0,0,0.12); border-radius: 16px; width: 320px; overflow: hidden; box-shadow: 0 4px 24px rgba(0,0,0,0.08); }
    .display { background: #f8f7f4; padding: 1.5rem 1.25rem 1rem; text-align: right; border-bottom: 0.5px solid rgba(0,0,0,0.1); }
    .display .expr { font-size: 13px; color: #888780; min-height: 18px; margin-bottom: 4px; }
    .display .val { font-size: 36px; font-weight: 500; color: #2c2c2a; letter-spacing: -0.02em; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .buttons { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1px; background: rgba(0,0,0,0.1); }
    .btn { background: #fff; border: none; padding: 0; height: 70px; font-size: 18px; font-weight: 400; color: #2c2c2a; cursor: pointer; transition: background 0.1s; }
    .btn:hover { background: #f1efe8; }
    .btn:active { background: #d3d1c7; transform: scale(0.96); }
    .btn.op { color: #185FA5; font-weight: 500; }
    .btn.action { color: #5f5e5a; font-size: 15px; }
    .btn.eq { background: #185FA5; color: #fff; font-size: 22px; }
    .btn.eq:hover { background: #0C447C; }
    .btn.eq:active { background: #042C53; }
    .btn.zero { grid-column: span 2; }
  </style>
</head>
<body>
  <div class="calc">
    <div class="display">
      <div class="expr" id="expr"></div>
      <div class="val" id="val">0</div>
    </div>
    <div class="buttons">
      <button class="btn action" data-action="clear">AC</button>
      <button class="btn action" data-action="sign">+/−</button>
      <button class="btn action" data-action="percent">%</button>
      <button class="btn op" data-op="/">÷</button>
      <button class="btn" data-num="7">7</button>
      <button class="btn" data-num="8">8</button>
      <button class="btn" data-num="9">9</button>
      <button class="btn op" data-op="*">×</button>
      <button class="btn" data-num="4">4</button>
      <button class="btn" data-num="5">5</button>
      <button class="btn" data-num="6">6</button>
      <button class="btn op" data-op="-">−</button>
      <button class="btn" data-num="1">1</button>
      <button class="btn" data-num="2">2</button>
      <button class="btn" data-num="3">3</button>
      <button class="btn op" data-op="+">+</button>
      <button class="btn zero" data-num="0">0</button>
      <button class="btn" data-action="dot">.</button>
      <button class="btn eq" data-action="eq">=</button>
    </div>
  </div>
  <script>
    let current = '0', prev = '', op = null, justEvaled = false;
    const valEl = document.getElementById('val');
    const exprEl = document.getElementById('expr');

    function fmt(n) {
      let s = parseFloat(n.toPrecision(10)).toString();
      if (s.length > 10) s = parseFloat(n.toPrecision(7)).toString();
      return s;
    }

    function updateDisplay() {
      valEl.textContent = current;
      valEl.style.fontSize = current.length > 9 ? '22px' : current.length > 6 ? '28px' : '36px';
    }

    function calculate(a, b, o) {
      a = parseFloat(a); b = parseFloat(b);
      if (o === '+') return a + b;
      if (o === '-') return a - b;
      if (o === '*') return a * b;
      if (o === '/') return b === 0 ? null : a / b;
    }

    document.querySelectorAll('.btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const num = btn.dataset.num;
        const action = btn.dataset.action;
        const oper = btn.dataset.op;

        if (num !== undefined) {
          if (current === '0' || justEvaled) { current = num; justEvaled = false; }
          else if (current.length < 12) current += num;
          updateDisplay();
        }

        if (oper) {
          if (op && !justEvaled) {
            const res = calculate(prev, current, op);
            if (res === null) { current = 'Error'; op = null; prev = ''; updateDisplay(); return; }
            current = fmt(res);
          }
          prev = current; op = oper;
          const opSymbol = {'+':'+','-':'−','*':'×','/':'÷'}[oper];
          exprEl.textContent = prev + ' ' + opSymbol;
          justEvaled = true;
          updateDisplay();
        }

        if (action === 'eq' && op) {
          const res = calculate(prev, current, op);
          const opSymbol = {'+':'+','-':'−','*':'×','/':'÷'}[op];
          exprEl.textContent = prev + ' ' + opSymbol + ' ' + current + ' =';
          if (res === null) { current = 'Error'; }
          else { current = fmt(res); }
          op = null; prev = ''; justEvaled = true;
          updateDisplay();
        }

        if (action === 'clear') {
          current = '0'; prev = ''; op = null; justEvaled = false;
          exprEl.textContent = '';
          updateDisplay();
        }

        if (action === 'sign') {
          if (current !== '0' && current !== 'Error') {
            current = current.startsWith('-') ? current.slice(1) : '-' + current;
            updateDisplay();
          }
        }

        if (action === 'percent') {
          if (!isNaN(parseFloat(current))) {
            current = fmt(parseFloat(current) / 100);
            updateDisplay();
          }
        }

        if (action === 'dot') {
          if (justEvaled) { current = '0'; justEvaled = false; }
          if (!current.includes('.')) current += '.';
          updateDisplay();
        }
      });
    });
  </script>
</body>
</html>
