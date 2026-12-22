(() => {

  /* ===================== NELACOSTE AURORA ===================== */
  (function () {
    var holo = "linear-gradient(90deg,#6ff7d6,#6fb4ff,#b18bff,#ff8fd4,#ffd39a,#6ff7d6)";
    var base = "rgba(12,13,28,.86)";
    function list(sel, p) { return sel.split(",").map(function (s) { return p + s.trim(); }).join(","); }

    /* панели: тёмное стекло + бегущая радужная кромка сверху */
    var panels = list(".modal-container-wrapper,.window-bg,.inventory-main,.inventory-extra__container,.inventory-container__info__container,.inventory-action__modal,.trade__card,.trade-items__container,.manage__container,.stall__goods,.stall__head,.auction--container,.fuel__container,.info-card,.casino-exchange__container,.login-form,.registration-form,.radmir-chat-input__input", "body #app ")
      + ",body .mods-loader-notification";
    /* мелкие плашки HUD: переливающаяся рамка */
    var chips = list(".twenty-six .icon,.twenty-six .bonus,.twenty-six .server-value,.twenty-six .param,.twenty-six .hud-bottom__wanted,.ts-speedometer,.ts-speedometer .speed-wrapper,.hud-radmir-radar", "body #app ")
      + " ,body .twenty-six .icon,body .twenty-six .bonus,body .twenty-six .server-value,body .twenty-six .param,body .twenty-six .hud-bottom__wanted,body .ts-speedometer,body .ts-speedometer .speed-wrapper";
    /* выбранное и кнопки: сплошной перламутр */
    var fills = list(".window-table__item.selected,.window-button:first-child,.window-button:hover,.fuel__button,.trade__button:hover,.craft__result-btn,.inventory-capacity__bar__fill,.inventory-wear__bar__fill,.range-slider-fill,.login-form__button,.authorization-field__button", "body #app ");
    var fillText = fills.split(",").map(function (s) { return s + "," + s + " *"; }).join(",");

    var css = [
      "@keyframes aurora-flow{0%{background-position:0% 0%}100%{background-position:200% 0%}}",
      "@keyframes aurora-edge{0%,100%{border-color:#6ff7d6;box-shadow:0 0 1.2vh rgba(111,247,214,.35)}25%{border-color:#6fb4ff;box-shadow:0 0 1.2vh rgba(111,180,255,.35)}50%{border-color:#b18bff;box-shadow:0 0 1.2vh rgba(177,139,255,.35)}75%{border-color:#ff8fd4;box-shadow:0 0 1.2vh rgba(255,143,212,.35)}}",
      "@keyframes aurora-text{0%,100%{color:#6ff7d6}25%{color:#6fb4ff}50%{color:#b18bff}75%{color:#ff8fd4}}",

      panels + "{background-color:" + base + "!important;background-image:" + holo + ",linear-gradient(160deg,rgba(111,180,255,.14),rgba(177,139,255,.05) 45%,rgba(255,143,212,.10))!important;background-size:200% .35vh,100% 100%!important;background-repeat:repeat-x,no-repeat!important;background-position:0% 0%;animation:aurora-flow 6s linear infinite!important;border-radius:1.6vh!important;color:#f4f6ff}",

      chips + "{border:.15vh solid #6fb4ff;animation:aurora-edge 6s linear infinite!important}",
      list(".twenty-six .param,.twenty-six .hud-bottom__wanted,.ts-speedometer,.ts-speedometer .speed-wrapper", "body #app ") + ",body .twenty-six .param,body .twenty-six .hud-bottom__wanted,body .ts-speedometer,body .ts-speedometer .speed-wrapper{background-color:rgba(12,13,28,.62)!important}",
      "body .twenty-six .param.danger,body #app .twenty-six .param.danger{animation:none!important;border-color:#ff4d5e!important;box-shadow:0 0 1.4vh rgba(255,60,80,.55)!important}",

      fills + "{background-color:#b9c6ff!important;background-image:" + holo + "!important;background-size:200% 100%!important;background-repeat:repeat-x!important;animation:aurora-flow 4s linear infinite!important;border-color:transparent!important}",
      fillText + "{color:#10122a!important;text-shadow:none!important}",

      "body .ts-speedometer,body .ts-speedometer *{box-sizing:border-box}",
      "body .twenty-six .money .value,body .twenty-six .server-text span,body .ts-speedometer .speed-value .value,body #app .modal__title,body #app .window__title,body #app .fuel__title{animation:aurora-text 8s linear infinite!important}",
      "body #app .window-table__item{border-radius:1.2vh}",
      "body #app .window-table__item:hover:not(.selected){background:rgba(111,180,255,.18)!important}"
    ].join("\n");

    function apply() {
      var s = document.getElementById("nelacoste-aurora");
      if (!s) { s = document.createElement("style"); s.id = "nelacoste-aurora"; s.textContent = css; }
      document.head.appendChild(s); // последним в head, чтобы перебивать остальные стили
    }
    apply();
    setTimeout(apply, 3000);
    setTimeout(apply, 8000);
  })();

  /* ============ AURORA HUD: карточка оружия, радар с часами, круглый спидометр ============ */
  (function () {
    if (window.__nlHud) return;
    window.__nlHud = true;

    function ico(d, stroke) {
      return '<svg viewBox="0 0 24 24" ' + (stroke ? 'fill="none" stroke="#fff" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"' : 'fill="#fff"') + '><path d="' + d + '"/></svg>';
    }
    var I = {
      health: ico("M12 21S2.5 15.3 2.5 8.8A5 5 0 0 1 12 6.6a5 5 0 0 1 9.5 2.2C21.5 15.3 12 21 12 21z"),
      hunger: ico("M3 10c0-4 4-6 9-6s9 2 9 6zM3 12h18v3H3zM3 17h18c0 2-1.500 3-3 3H6c-1.500 0-3-1-3-3z"),
      armour: ico("M8 3l4 2 4-2 4 4-2 3v11H6V10L4 7z"),
      breath: ico("M12 3s7 7.500 7 12a7 7 0 0 1-14 0c0-4.500 7-12 7-12z"),
      freeze: ico("M12 2v20M3.500 7l17 10M3.500 17l17-10", 1),
      engine: ico("M4 9h3l2-3h6v3h3l3 2v6h-3l-2 2H8l-4-4z", 1),
      lights: ico("M13 5c5 0 8 3 8 7s-3 7-8 7zM3 7h6M3 12h6M3 17h6", 1),
      doors: ico("M3 17v-6l5-6h11l2 6v6zM3 11h18M13 5v12", 1),
      rem: ico("M12 3a2 2 0 1 0 .1 0M7 21v-9l5-3 5 3v9M7 11l10 9", 1),
      fuel: ico("M4 21V4h10v17M3 21h12M14 9h3l2 2v7a1.500 1.500 0 0 0 3 0V8l-3-3", 1),
      wash: ico("M9 3s6 6.500 6 10.500a6 6 0 0 1-12 0C3 9.500 9 3 9 3zM18 10s3 3.500 3 5.500a3 3 0 0 1-4 2.800", 1)
    };

    // циферблат: 0..360 км/ч, дуга от -108 до +108 градусов
    function dial() {
      var out = '<circle class="nl-face" cx="100" cy="100" r="97"/>', v, a, p;
      function pt(deg, r) {
        var t = deg * Math.PI / 180;
        return [(100 + r * Math.sin(t)).toFixed(1), (100 - r * Math.cos(t)).toFixed(1)];
      }
      for (v = 0; v <= 360; v += 10) {
        a = -108 + v * 0.6;
        var big = v % 30 === 0, p1 = pt(a, 93), p2 = pt(a, big ? 85 : 89);
        out += '<line x1="' + p1[0] + '" y1="' + p1[1] + '" x2="' + p2[0] + '" y2="' + p2[1] + '" stroke="#fff" stroke-opacity="' + (big ? 0.9 : 0.4) + '" stroke-width="' + (big ? 2 : 1) + '"/>';
        if (big) { p = pt(a, 73); out += '<text x="' + p[0] + '" y="' + (+p[1] + 4) + '" text-anchor="middle">' + v + "</text>"; }
      }
      return '<svg class="nl-dial" viewBox="0 0 200 200">' + out +
        '<g class="nl-needle" transform="rotate(-108 100 100)"><polygon points="96.500,101 99.200,30 100.800,30 103.500,101" fill="#fff"/></g>' +
        '<circle cx="100" cy="100" r="13" fill="#05060a" stroke="#fff" stroke-opacity=".25" stroke-width="2"/></svg>';
    }

    function pill(k) { return '<div class="nl-pill nl-' + k + '">' + I[k] + "<span>100</span></div>"; }
    function ind(k) { return '<div class="nl-ind nl-' + k + '">' + I[k] + "</div>"; }

    var html =
      '<div class="nl-top">' +
        '<div class="nl-server nl-line">SERVER <span>01</span></div>' +
        '<div class="nl-row">' +
          '<div class="nl-pills">' + pill("health") + pill("hunger") + pill("armour") + pill("breath") + pill("freeze") + "</div>" +
          '<div class="nl-side">' +
            '<div class="nl-card nl-line">' +
              '<div class="nl-gun"><img><div class="nl-ammo"></div></div>' +
              '<div class="nl-money">$ 0</div>' +
            "</div>" +
            '<div class="nl-wanted"></div>' +
            '<div class="nl-zone">Безопасная зона</div>' +
          "</div>" +
        "</div>" +
      "</div>" +
      '<div class="nl-clock">00:00:00</div>' +
      '<div class="nl-speed">' +
        '<div class="nl-panel">' +
          '<div class="nl-inds">' + ind("engine") + ind("lights") + ind("doors") + ind("rem") + "</div>" +
          '<div class="nl-tank"><div>' + I.fuel + '<span class="nl-fuel">0</span>L</div><div>' + I.wash + '<span class="nl-wash">0</span>%</div></div>' +
          '<div class="nl-mileage"><span>000000</span> km</div>' +
        "</div>" +
        '<div class="nl-gauge">' + dial() +
          '<div class="nl-turns"><i class="nl-left">&#8592;</i><i class="nl-right">&#8594;</i></div>' +
          '<div class="nl-digits">000</div><div class="nl-unit">km/h</div>' +
        "</div>" +
      "</div>";

    var box = "background:rgba(14,16,22,.86);";
    var holo = "linear-gradient(90deg,#6ff7d6,#6fb4ff,#b18bff,#ff8fd4,#ffd39a,#6ff7d6)";
    var css = [
      "body #app .hud-radmir-info,body #app .hud-radmir-speedometer{display:none!important}",
      "#nl-hud{position:fixed;left:0;top:0;width:100vw;height:100vh;pointer-events:none;z-index:-1;color:#fff;font-family:'SF Pro',Arial,sans-serif;font-weight:700}",
      "#nl-hud *{box-sizing:border-box}",
      "#nl-hud svg{display:block}",
      "@keyframes nl-flow{0%{background-position:0% 0%}100%{background-position:200% 0%}}",
      "@keyframes nl-ring{0%,100%{stroke:#6ff7d6}25%{stroke:#6fb4ff}50%{stroke:#b18bff}75%{stroke:#ff8fd4}}",
      "#nl-hud .nl-line{background-color:rgba(14,16,22,.86);background-image:" + holo + ";background-size:200% .25vh;background-repeat:repeat-x;background-position:0% 100%;animation:nl-flow 6s linear infinite}",
      "@keyframes nl-flow{0%{background-position:0% 100%}100%{background-position:200% 100%}}",
      ".nl-top{position:absolute;right:1.8vh;top:1.8vh;display:flex;flex-direction:column;align-items:flex-end}",
      ".nl-server{font-size:1.8vh;padding:.4vh .8vh .5vh;border-radius:.6vh;margin-bottom:.5vh}",
      ".nl-row{display:flex;align-items:flex-start}",
      ".nl-pills{display:flex;flex-direction:column;align-items:flex-end;margin-right:.7vh}",
      ".nl-pill{" + box + "width:6vh;height:2.5vh;margin-bottom:.65vh;border-radius:.8vh;display:flex;align-items:center;justify-content:center;font-size:1.55vh}",
      ".nl-pill svg{width:1.7vh;height:1.7vh;margin-right:.45vh}",
      ".nl-pill.nl-low{color:#ff4d5e}",
      ".nl-side{width:19.5vh;display:flex;flex-direction:column;align-items:flex-end}",
      ".nl-card{width:19.5vh;border-radius:1vh;padding:0 .8vh}",
      ".nl-gun{position:relative;height:11.8vh;display:flex;align-items:center;justify-content:center;border-bottom:.15vh solid rgba(255,255,255,.3)}",
      ".nl-gun img{width:10.5vh;height:10.5vh}",
      ".nl-ammo{position:absolute;right:0;bottom:.4vh;font-size:1.4vh}",
      ".nl-money{text-align:center;font-size:1.8vh;padding:.8vh 0}",
      ".nl-wanted{font-size:2vh;color:#ffd24a;margin-top:.5vh}",
      ".nl-zone{display:none;margin-top:.5vh;font-size:1.4vh;padding:.4vh 1vh;border-radius:.8vh;background:rgba(60,140,30,.75)}",
      ".nl-clock{position:absolute;left:11.5vh;width:25.7vh;bottom:2.6vh;text-align:center;font-size:2.1vh;text-shadow:0 .2vh .5vh #000}",
      "body #app .hud-radmir-radar,body #app .hud-hassle-map{left:11.5vh!important;bottom:6.4vh!important;width:25.7vh!important;height:16.7vh!important;transform:none!important;border:.45vh solid #07080c!important;border-radius:1.6vh!important;overflow:hidden!important}",
      ".nl-speed{display:none;position:absolute;right:2.1vh;bottom:2.1vh;width:34vh;height:24.2vh}",
      ".nl-panel{" + box + "position:absolute;left:0;bottom:0;width:20vh;height:13vh;border-radius:1.4vh}",
      ".nl-inds{position:absolute;left:1vh;top:1vh}",
      ".nl-ind{width:2.3vh;height:2.3vh;margin-bottom:.4vh;border-radius:.5vh;background:rgba(255,255,255,.12);padding:.4vh;opacity:.4}",
      ".nl-ind.nl-on{opacity:1;background:rgba(111,180,255,.55)}",
      ".nl-ind svg{width:1.5vh;height:1.5vh}",
      ".nl-tank{position:absolute;left:4.2vh;bottom:3.6vh;width:5.6vh;padding:.3vh .5vh;border-radius:.6vh;background:rgba(255,255,255,.1);font-size:1.25vh}",
      ".nl-tank div{display:flex;align-items:center}",
      ".nl-tank svg{width:1.3vh;height:1.3vh;margin-right:.4vh}",
      ".nl-mileage{position:absolute;left:1vh;bottom:.8vh;padding:.2vh .6vh;border-radius:.6vh;background:rgba(255,255,255,.1);font-size:1.4vh}",
      ".nl-gauge{position:absolute;right:0;top:0;width:24.2vh;height:24.2vh}",
      ".nl-dial{width:24.2vh;height:24.2vh}",
      ".nl-dial text{fill:#fff;font-size:11px;font-weight:700}",
      ".nl-face{fill:#101218;stroke:#6fb4ff;stroke-width:3;animation:nl-ring 8s linear infinite}",
      ".nl-turns{position:absolute;left:0;width:100%;top:14vh;text-align:center;font-size:1.8vh}",
      ".nl-turns i{font-style:normal;margin:0 .4vh;opacity:.3}",
      ".nl-turns i.nl-on{opacity:1;color:#6ff7a0}",
      ".nl-digits{position:absolute;left:8.6vh;width:7vh;top:16.6vh;text-align:center;font-size:2.5vh;border-radius:.7vh;background:rgba(255,255,255,.12)}",
      ".nl-unit{position:absolute;left:0;width:100%;top:20.2vh;text-align:center;font-size:1.3vh}"
    ].join("\n");

    var root, el = {}, cache = {};
    function q(s) { return root.querySelector(s); }
    function set(key, value, fn) { if (cache[key] !== value) { cache[key] = value; fn(value); } }
    function on(v) { return v !== undefined && v !== null && v !== false && +v !== 0; }
    function two(n) { return (n < 10 ? "0" : "") + n; }

    function param(name, value, show, low) {
      set(name, value + "|" + show, function () {
        var p = q(".nl-" + name);
        p.style.display = show ? "flex" : "none";
        p.querySelector("span").textContent = Math.round(value);
        p.classList.toggle("nl-low", low);
      });
    }

    function update() {
      var hud = window.interface("Hud"), info = hud.info || {};
      set("show", +info.show !== 0, function (v) { root.style.display = v ? "block" : "none"; });
      set("server", hud.server, function (v) { if (v > 0) q(".nl-server span").textContent = two(+v); });

      var h = +info.health || 0, f = +info.hunger || 0, a = +info.armour || 0;
      param("health", h, true, h <= 25);
      param("hunger", f, true, f <= 25);
      param("armour", a, true, false);
      var br = info.breath === undefined ? 100 : +info.breath;
      param("breath", br, br < 100, br <= 25);
      param("freeze", +info.freeze || 0, on(info.isShowFreeze), false);

      var w = +info.weapon || 0;
      // картинки оружия берутся из самой игры
      set("weapon", w, function () { var img = q(".nl-gun img"); img.style.display = ""; img.src = "images/hud/" + w + ".png"; });
      set("ammo", w >= 16 ? (info.ammoInClip || 0) + " / " + (info.totalAmmo || 0) : "", function (v) { q(".nl-ammo").textContent = v; });
      set("money", +info.money || 0, function (v) { q(".nl-money").textContent = "$ " + String(v).replace(/\B(?=(\d{3})+(?!\d))/g, "."); });
      set("wanted", Math.max(0, Math.min(6, +info.wanted || 0)), function (v) { q(".nl-wanted").textContent = new Array(v + 1).join("\u2605"); });

      var d = new Date();
      set("clock", two(d.getHours()) + ":" + two(d.getMinutes()) + ":" + two(d.getSeconds()), function (v) { q(".nl-clock").textContent = v; });

      var sp = hud.speedometer || {}, p = sp.params || {};
      set("car", on(p.show), function (v) { q(".nl-speed").style.display = v ? "block" : "none"; });
      if (!on(p.show)) return;
      var v = Math.max(0, Math.round(+p.speed || 0));
      set("speed", v, function () {
        q(".nl-needle").setAttribute("transform", "rotate(" + (-108 + Math.min(v, 360) * 0.6) + " 100 100)");
        q(".nl-digits").textContent = ("00" + v).slice(-Math.max(3, String(v).length));
      });
      var fuel = Math.floor(+p.fuel || 0);
      if (sp.maxFuel) fuel = Math.min(fuel, sp.maxFuel);
      set("fuel", fuel, function (x) { q(".nl-fuel").textContent = x; });
      set("wash", Math.floor(100 * (+p.wash || 0)), function (x) { q(".nl-wash").textContent = x; });
      set("mileage", ("000000" + (parseInt(p.mileage, 10) || 0)).slice(-6), function (x) { q(".nl-mileage span").textContent = x; });
      var map = { engine: p.temperature, lights: p.lights, doors: p.doors, rem: p.rem, left: p.left, right: p.right };
      Object.keys(map).forEach(function (k) {
        set(k, on(map[k]), function (x) { q(".nl-" + k).classList.toggle("nl-on", x); });
      });
    }

    function start() {
      var style = document.createElement("style");
      style.textContent = css;
      document.head.appendChild(style);
      root = document.createElement("div");
      root.id = "nl-hud";
      root.innerHTML = html;
      (document.getElementById("app") || document.body).appendChild(root);
      q(".nl-gun img").onerror = function () { this.style.display = "none"; };

      var hud = window.interface("Hud");
      ["showGreenZoneTab", "hideGreenZoneTab"].forEach(function (name, i) {
        var original = hud[name];
        hud[name] = function () {
          q(".nl-zone").style.display = i === 0 ? "block" : "none";
          if (typeof original === "function") return original.apply(this, arguments);
        };
      });

      setInterval(function () { try { update(); } catch (e) { console.log("[AuroraHud] " + e); } }, 50);
    }

    var wait = setInterval(function () {
      if (typeof window.interface === "function" && window.interface("Hud") && window.interface("Hud").info) {
        clearInterval(wait);
        start();
      }
    }, 500);
  })();

  const n = "https://mloader-ru.seversystem.ru:2222";
  const a = "NELACOSTE AURORA";

  function r(e) {
    return `${n}/GetFont?path=${encodeURIComponent(e)}`;
  }

  const i = {
    events: {
      connection: true,

      send(n, e = {}) {
        if (!this.connection) {
          return { callback: () => {} };
        }

        const o = new XMLHttpRequest();
        o.open("POST", "http://localhost:8159", true);
        o.setRequestHeader("Content-Type", "application/json");

        let a = () => {};

        o.onreadystatechange = () => {
          if (o.readyState === XMLHttpRequest.DONE && o.status === 200) {
            a(o.responseText);
          }
        };

        o.onerror = () => {
          this.connection = false;
          i.logger.createLog("ModsLoader", "(error) [events] Connection was closed...");
          a();
        };

        // формат запросов nelacoste-mods.asi
        o.send(JSON.stringify(
          n === "File:Read" ? { event: "readFile", file: e.path }
          : n === "File:Write" ? { event: "writeFile", file: e.path, data: e.content }
          : { event: n, args: e }
        ));

        return {
          callback(n) {
            if (typeof n === "function") a = n;
          }
        };
      },

      init() {
        return new Promise((n) => {
          i.events.send("Plugin:Version").callback((e) => {
            if (!e) {
              n();
              return;
            }
            const [o, a] = e.split(" ");
            i.logger.createLog("ModsLoader", `(info) Plugin info: ${o} ${a}`);
            n();
          });
        });
      }
    },
    exchange: {
      events: {},

      on(n, e) {
        if (!this.events[n]) this.events[n] = [];
        this.events[n].push({ handler: e });
      },

      emit(n, ...e) {
        if (this.events[n]) {
          const o = this.events[n];
          for (let n = 0; n < o.length; n++) {
            if (o[n].handler(...e) === false) {
              o.splice(n, 1);
              n--;
            }
          }
        }
      }
    },
    utils: {
      createScript(n, e = "") {
        const o = document.createElement("script");
        o.type = "text/javascript";
        o.innerHTML = n;
        if (e) o.className = e;
        document.head.appendChild(o);
      },

      loadScript(n, e = () => {}) {
        const o = document.createElement("script");
        o.type = "text/javascript";
        o.src = n;
        o.onload = () => e(true);
        o.onerror = () => e(false);
        document.head.appendChild(o);
      },

      createStyles(n, e = "") {
        const o = document.createElement("style");
        o.innerHTML = n;
        if (e) o.className = e;
        document.head.appendChild(o);
      },

      loadStyles(n) {
        const e = document.createElement("link");
        e.rel = "stylesheet";
        e.href = n;
        document.head.appendChild(e);
      },

      getTimeStamp() {
        const n = new Date();
        return [
          String(n.getHours()).padStart(2, "0"),
          String(n.getMinutes()).padStart(2, "0"),
          String(n.getSeconds()).padStart(2, "0"),
          String(n.getMilliseconds()).padStart(3, "0")
        ].join(":");
      },

      isNumber(n) {
        return !isNaN(n) && typeof n === "number";
      },

      stringToBool(n) {
        if (typeof n !== "string") return false;
        const e = n.trim().toLowerCase();
        return e === "true" || e === "1";
      },

      hexToInt(n) {
        return parseInt(
          n.trim().startsWith("0x") ? n.trim().slice(2) : n.trim(),
          16
        );
      },

      isGame() {
        return window.navigator.userAgent.toLowerCase().includes("cohtml");
      }
    },
    openInterfaceOptions: {
      multipleListeners: [],
      listeners: [],
      closeInterfaceListeners: [],

      addListenerToOpenInterface({ forInterface: n = "", callBack: e, notShow: o }) {
        this.multipleListeners.push({ forInterface: n, callBack: e, notShow: o });
        i.logger.createLog(
          "ModsLoader",
          `(info) [addListenerToOpenInterface] Function added for ${n} interface`
        );
      },

      setListenerToOpenInterface(n, e) {
        this.listeners[n] = e;
        i.logger.createLog(
          "ModsLoader",
          `(info) [setListenerToOpenInterface] Function added for ${n} interface`
        );
      },

      setListenerToCloseInterface(n, e) {
        this.closeInterfaceListeners[n] = e;
        i.logger.createLog(
          "ModsLoader",
          `(info) [setListenerToCloseInterface] Function added for ${n} interface`
        );
      },

      removeListenerFromCloseInterface(n) {
        if (this.closeInterfaceListeners[n] !== void 0) {
          delete this.closeInterfaceListeners[n];
          i.logger.createLog(
            "ModsLoader",
            `(info) [removeListenerFromCloseInterface] Function removed for ${n} interface`
          );
        }
      },

      removeListenerToOpenInterface(n) {
        this.multipleListeners = this.multipleListeners.filter(
          (e) => e.forInterface !== n
        );
      },

      init() {
        window.openInterface = new Proxy(window.openInterface, {
          apply(n, e, o) {
            const a = o[0];
            const t = i.openInterfaceOptions.multipleListeners.filter(
              (n) => n.forInterface === a
            );

            if (
              i.openInterfaceOptions.listeners[a] !== void 0 &&
              i.openInterfaceOptions.listeners[a](o) === 0
            ) {
              return false;
            }

            for (const n of t) {
              n.callBack(o);
              if (n.notShow === true) return false;
            }

            return Reflect.apply(n, e, o);
          }
        });

        window.closeInterface = new Proxy(window.closeInterface, {
          apply(n, e, o) {
            const a = o[0];
            const t = i.openInterfaceOptions.closeInterfaceListeners[a];

            if (t === void 0 || t(o) !== 0) {
              return Reflect.apply(n, e, o);
            }
            return false;
          }
        });
      }
    },
    runtime: {
      attemptInitialization(n, e = 250, o = "") {
        try {
          n();
        } catch (a) {
          i.logger.createLog(
            "ModsLoader",
            `(warning)${o ? " [" + o + "]" : ""} Attempt Initialization failed --> ${a}...`
          );
          setTimeout(() => i.runtime.attemptInitialization(n, e, o), e);
        }
      },

      executeFunctionWhen(n, e, o = "executeFunctionWhen", a = 50) {
        try {
          let o = setInterval(() => {
            if (e() === true) {
              n();
              clearInterval(o);
              return;
            }
          }, a);
        } catch (n) {
          i.logger.createLog(
            "ModsLoader",
            `(error) [executeFunctionWhen] Error in [${o}] -> ${n}`
          );
        }
      },

      setHooks() {
        const n = i.phoneApps.data.appsToAddToPhone;

        i.openInterfaceOptions.addListenerToOpenInterface({
          forInterface: "Phone",
          callBack: () => {
            i.logger.createLog("ModsLoader", "(info) Opened interface Phone");

            if (n.length !== 0 && !i.phoneApps.data.isHookSet) {
              i.phoneApps.data.isHookSet = true;

              try {
                this.executeFunctionWhen(
                  () => {
                    App.$.refs.Phone[0].onUnlock = new Proxy(
                      App.$.refs.Phone[0].onUnlock,
                      {
                        apply(n, e, o) {
                          try {
                            i.runtime.executeFunctionWhen(
                              () => {
                                i.phoneApps.showNewAppsInPhone();
                                i.logger.createLog(
                                  "ModsLoader",
                                  "(info) Added icons apps in phone"
                                );
                              },
                              () => document.querySelector(".main-screen__apps-list") !== null
                            );
                          } catch (n) {
                            i.logger.createLog(
                              "ModsLoader",
                              "(error) Error while adding apps in phone " + n
                            );
                          }
                          return Reflect.apply(n, e, o);
                        }
                      }
                    );
                    i.logger.createLog(
                      "ModsLoader",
                      "(info) Unlock hook set in Phone success"
                    );
                  },
                  () => typeof App.$.refs.Phone === "object",
                  "set phone proxy"
                );
              } catch (n) {
                i.logger.createLog(
                  "ModsLoader",
                  "(error) Unlock hook set in Phone failed -> " + n
                );
              }
            }
          },
          notShow: false
        });
      }
    },
    notification: {
      icons: {
        success: {
          icon: "", 
          color: "#4ca476"
        },
        error: {
          icon: "",
          color: "#e92f3f"
        },
        info: {
          icon: "",
          color: "#1f9de0"
        }
      },

      notifications: [],
      notificationDelay: 0,

      show(n, e = "info", o = 3e3) {
        if (!n || !e || !i.utils.isNumber(o)) return;

        const a = document.createElement("div");
        a.className = `mods-loader-notification mods-loader-${e}`;
        a.style.borderLeft = `5px solid ${i.notification.icons[e].color}`;

        const t = this.notifications.length;
        this.notifications.push(a);
        a.style.bottom = `${30 + t * 70}px`;

        const r = document.createElement("img");
        r.className = "mods-loader-icon";
        r.src = i.notification.icons[e].icon;
        a.appendChild(r);

        const d = document.createElement("span");
        d.style.flexGrow = "1";
        d.textContent = n;
        a.appendChild(d);

        const p = document.createElement("div");
        p.className = "mods-loader-progress-bar";

        const s = document.createElement("div");
        s.className = "mods-loader-progress";
        s.style.backgroundColor = i.notification.icons[e].color;
        s.style.width = "100%";
        p.appendChild(s);
        a.appendChild(p);

        const l = this.notificationDelay;
        this.notificationDelay += 500;

        setTimeout(() => {
          document.body.appendChild(a);

          setTimeout(() => {
            a.classList.add("show", "mods-loader-slide-in");

            setTimeout(() => {
              s.style.transitionDuration = `${o}ms`;
              s.style.width = "0%";
            }, 50);
          }, 100);

          setTimeout(() => {
            const n = this.notifications.indexOf(a);
            if (n !== -1) {
              this.notifications.splice(n, 1);
              this.notifications.forEach((n, e) => (n.style.bottom = `${30 + e * 70}px`));
            }

            a.classList.remove("show");

            setTimeout(() => {
              if (a.parentNode) document.body.removeChild(a);
            }, 200);
          }, o);

          setTimeout(
            () => (this.notificationDelay = Math.max(0, this.notificationDelay - 500)),
            o
          );
        }, l);

        i.logger.createLog("ModsLoader", `(info) Show notification -> ${n}`);
      },

      init() {
        i.utils.createStyles(
          `
          .mods-loader-notification {
            display: flex;
            align-items: center;
            position: fixed;
            right: 30px;
            font-weight: 700;
            font-size: 17px;
            color: #464646;
            background-color: #f5f5f5;
            border-radius: 7px;
            box-shadow: 0 2px 45px rgba(0,0,0,.5);
            text-shadow: -3px 3px 20px rgba(0,0,0,.3);
            padding: 14px;
            margin-bottom: 10px;
            opacity: 0;
            transition: opacity .5s, bottom .5s;
            z-index: 1000;
          }
          .mods-loader-notification.show { opacity: 1; }
          .mods-loader-notification .mods-loader-icon {
            width: 34px;
            height: 34px;
            margin-right: 14px;
            vertical-align: middle;
          }
          .mods-loader-notification .mods-loader-progress-bar {
            height: 3px;
            border-radius: 5px;
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
          }
          .mods-loader-notification .mods-loader-progress {
            border-radius: 5px;
            height: 100%;
            background-color: currentColor;
            transition: width linear;
          }
          .mods-loader-slide-in { animation: .7s forwards notificationSlideIn; }
          @keyframes notificationSlideIn {
            0% { right: -250px; }
            100% { right: 30px; }
          }
          .input-field__inner-border,
          .input-field__outer-border { display: none; }
          `,
          "ModsLoaderNotifications"
        );

        i.logger.createLog("ModsLoader", "(info) Notifications inited...");
      }
    },
    game: {
      chat: {
        registeredCommands: {},

        sendInput(n) {
          window.sendChatInput(n);
        },

        addMessage(n, e = "FFFFFF") {
          window.interface("Hud").$refs.chat.add(`{${e}}${n}`);
        },

        registerCommand(n, e) {
          if (Object.keys(this.registeredCommands).length === 0) {
            window.sendChatInput = new Proxy(window.sendChatInput, {
              apply(n, e, o) {
                let [a, ...t] = o.join("").trim().split(/\s+/);
                let r = i.game.chat.registeredCommands[a] !== void 0;
                let d = r ? i.game.chat.registeredCommands[a](t) : 1;

                if (!r || d !== 0) return Reflect.apply(n, e, o);
              }
            });
            i.logger.createLog(
              "ModsLoader",
              "(info) [registerCommand] Set proxy to sendChatInput"
            );
          }

          this.registeredCommands[n] = e;
          i.logger.createLog(
            "ModsLoader",
            "(info) [registerCommand] Registered new command: " + n
          );
        }
      },
      interface: {
        data: {
          dialog: {
            originalSendClientEvent: null,
            originalAddDialogInQueue: null
          }
        },

        replaceImmortalityProgress() {
          const n = document.createElement("style");
          n.innerHTML = `
            #app .immortality-progress-bar .immortality-progress-bar_background,
            #app .immortality-progress-bar .circle-progress__svg {
              display: none;
            }
            #app .immortality-progress-bar .immortality-progress-bar__icon {
              left: -11.4vh;
              bottom: -2.2vh;
            }
          `;
          document.head.appendChild(n);
        },

        createGameText(n = -1, e = "TEXT", o = 1e3) {
          window.interface("GameText").add("[" + n + ',"' + e + '",' + o + ",0,-1,1]");
        },

        createScreenNotification(n = 1, e = "Заголовок", o = "Текст уведомления", a = "FFFFFF", t = 1e3) {
          window.interface("ScreenNotification").add(JSON.stringify([n, e, o, a, t]));
        },

        createDialog(
          n = 0,
          a = "Title",
          r = "SubTitle",
          d = "Выбрать",
          p = "Закрыть",
          s = "Content",
          l = () => {},
          c = () => {}
        ) {
          if (this.data.dialog.originalSendClientEvent == null) {
            this.data.dialog.originalSendClientEvent = window.sendClientEvent;
            this.data.dialog.originalAddDialogInQueue = window.addDialogInQueue;

            window.sendClientEvent = new Proxy(window.sendClientEvent, {
              apply(n, e, o) {
                try {
                  if (o.includes("OnDialogResponse") && window.isFakeDialog) {
                    window.sendClientEvent = i.game.interface.data.dialog.originalSendClientEvent;
                    i.game.interface.data.dialog.originalSendClientEvent = null;

                    window.addDialogInQueue = i.game.interface.data.dialog.originalAddDialogInQueue;
                    i.game.interface.data.dialog.originalAddDialogInQueue = null;

                    if (o[3] == 0) c();
                    else if (o[3] == 1)
                      l(o[5].replace('<p style="color: #">', "").replace("</p>", ""));

                    return false;
                  }
                } catch (n) {
                  i.logger.createLog(
                    "ModsLoader",
                    `(error) [createDialog] Error ${n}...`
                  );
                }

                return Reflect.apply(n, e, o);
              }
            });

            window.addDialogInQueue = new Proxy(window.addDialogInQueue, {
              apply: (n, a, r) => {
                if (r.length > 1 && r[1].includes("modsLoaderDialog")) {
                  r[1] = r[1].replace("modsLoaderDialog", "");
                  window.isFakeDialog = true;
                  return Reflect.apply(n, a, r);
                } else {
                  window.isFakeDialog = false;
                  window.sendClientEvent = i.game.interface.data.dialog.originalSendClientEvent;
                  i.game.interface.data.dialog.originalSendClientEvent = null;
                  window.addDialogInQueue = i.game.interface.data.dialog.originalAddDialogInQueue;
                  i.game.interface.data.dialog.originalAddDialogInQueue = null;
                  return Reflect.apply(e, t, o);
                }
              }
            });
          }

          window.addDialogInQueue(
            `[0,${n},"${a}","${r}","${d}","${p}",0,0]`,
            "modsLoaderDialog" + s,
            0
          );
        },

        createNews(
          n = "Заголовок",
          e = "1.0",
          o = [1, 2],
          a = [
            ["Заголовок", "Описание", "image.png"],
            ["Заголовок", "Описание", "image.png"],
            ["Заголовок", "Описание", "image.png"]
          ]
        ) {
          window.openInterface("News").then(() => {
            const t = window.interface("News");
            t.setPageSizes(o);
            t.setTitle(n);
            t.setVersion(e);
            t.setCards(a);
          });
        }
      },
      player: {
        getNickname() {
          return window.App.$store.getters["player/nickName"];
        },

        getScore() {
          return window.App.$store.getters["player/level"];
        },

        getBankMoney() {
          return window.App.$store.getters["player/bankMoney"];
        },

        getSkinId() {
          return window.App.$store.getters["player/skinId"];
        },

        isConnected() {
          return window.App.$store.getters["player/isPlayerConnected"];
        }
      },
      init() {
        window.openInterface("GameText");
        window.openInterface("ScreenNotification");
        this.interface.replaceImmortalityProgress();
        i.logger.createLog("ModsLoader", "(info) Game inited...");
      }
    },

    phoneApps: {
      data: {
        htmlForApps: "",
        appsToAddToPhone: [],
        appContainer: null,
        openedApp: null,
        isHookSet: false
      },

      addNewApp({
        name: n = "app",
        iconUrl: e = "",
        getInnerHTML: o = () => {},
        onAppClose: a,
        onAppOpen: t,
        id: r
      }) {
        try {
          this.data.appsToAddToPhone.push({
            name: n,
            iconUrl: e,
            getInnerHTML: o,
            onAppClose: a,
            onAppOpen: t,
            id: r
          });

          this.data.htmlForApps += `
            <div class='app mods-loader-app-icon ${n}' data-app-name="${n}">
              <div class="img" style="background-image: url(${e})"></div>
            </div>
          `;

          i.logger.createLog(
            "ModsLoader",
            `(info) [addPhoneApp] ${n} will be added to phone apps`
          );
        } catch (n) {
          i.logger.createLog(
            "ModsLoader",
            `(error) [addPhoneApp] Error while adding app -> ${n}`
          );
        }
      },

      showNewAppsInPhone() {
        try {
          const n = document.querySelector(".main-screen__apps-list");
          n.insertAdjacentHTML("beforeend", this.data.htmlForApps);

          this.data.appsToAddToPhone.forEach((e) => {
            const o = n.querySelector(`.mods-loader-app-icon.${e.name}`);
            if (o) {
              o.addEventListener("click", () => {
                this.openApp(e.name);
              });
            }
          });

          i.logger.createLog(
            "ModsLoader",
            "(info) [showNewAppsInPhone] Showing app icons on phone screen success"
          );
        } catch (n) {
          i.logger.createLog(
            "ModsLoader",
            `(error) [showNewAppsInPhone] Error while showing app icons on phone screen -> ${n}`
          );
        }
      },

      openApp(n) {
        try {
          const e = this.data.appsToAddToPhone.find((e) => e.name === n);
          if (!e) throw new Error("App not found");

          this.data.openedApp = e;

          const o = document.querySelector(".main-screen.phone-screen").parentElement;
          this.data.appContainer = document.createElement("div");
          this.data.appContainer.className = `mods-loader-app-container ${e.id}`;

          this.data.appContainer.innerHTML = `
            <div class="mods-loader-app-preview" style="${e.previewCss}">
              <img src="${e.iconUrl}" alt="${e.name}">
            </div>
            <div class="mods-loader-app-content">
              ${e.getInnerHTML()}
            </div>
            <div class="mods-loader-app-bottom">
              <div class="mods-loader-app-bottom-line"></div>
            </div>
          `;

          this.data.appContainer
            .querySelector(".mods-loader-app-bottom")
            .addEventListener("click", () => i.phoneApps.closeApp());

          o.appendChild(this.data.appContainer);

          setTimeout(() => {
            this.data.appContainer.style.opacity = 1;
          }, 50);

          Promise.all(
            Array.from(document.querySelectorAll(".mods-loader-app-preview"))
              .flatMap((n) => n.getAnimations().map((n) => n.finished))
          ).then(() => {
            document.querySelector(".mods-loader-app-preview").remove();
          });

          e.onAppOpen();

          i.logger.createLog(
            "ModsLoader",
            `(info) [openPhoneApp] Opening ${n} in phone success`
          );
        } catch (e) {
          i.logger.createLog(
            "ModsLoader",
            `(error) [openPhoneApp] Error while opening ${n} in phone -> ${e}`
          );
        }
      },

      closeApp() {
        try {
          if (!this.data.openedApp || !this.data.appContainer)
            throw new Error("No app is currently open");

          this.data.appContainer.style.transform = "translate3d(0, -100%, 0)";

          setTimeout(() => {
            this.data.appContainer.remove();
          }, 300);

          this.data.openedApp.onAppClose();

          i.logger.createLog(
            "ModsLoader",
            `(info) [closeApp] Close ${this.data.openedApp.name} app success`
          );
        } catch (n) {
          i.logger.createLog(
            "ModsLoader",
            `(error) [closeApp] Error while closing app -> ${n}`
          );
        }
      },

      init() {
        i.utils.createStyles(`
          @keyframes fade-in { from { opacity: 0; } }
          @keyframes fade-out { to { opacity: 0; } }
          @keyframes slide-in { from { transform: translateY(1vh); } }

          .mods-loader-app-icon {
            height: 3.7vh;
            width: 3.7vh;
            display: flex;
            align-items: stretch;
            justify-content: center;
            cursor: pointer;
            margin-right: .9vh;
            margin-top: 1.4vh;
            align-items: center;
            flex-direction: column;
          }

          .mods-loader-app-bottom,
          .mods-loader-app-container,
          .mods-loader-app-preview {
            width: 100%;
            position: absolute;
            align-items: center;
            display: flex;
          }

          .mods-loader-app-icon > img {
            width: 3.333vh;
            height: 3.333vh;
          }

          .mods-loader-app-icon > span {
            color: #fff;
            font-size: .88vh;
          }

          .mods-loader-app-container {
            height: 100%;
            top: 0;
            transition: all .2s ease;
            opacity: 0;
          }

          .mods-loader-app-preview {
            animation: .2s cubic-bezier(.4,0,.2,1) .9s forwards fade-out;
            z-index: 10;
            height: 100%;
            top: 0;
            left: 0;
            background: #fff;
            justify-content: center;
          }

          .mods-loader-app-preview > img {
            width: 8vh;
            height: 8vh;
          }

          .mods-loader-app-content {
            background-color: #8a2be2;
            height: 100%;
          }

          .mods-loader-app-bottom {
            display: flex;
            align-items: center;
            flex-direction: column;
            bottom: 4.5vh;
            cursor: pointer;
            z-index: 99999;
          }

          .mods-loader-app-bottom-line {
            width: 5.9vh;
            height: .38vh;
            background: #fff;
            border-radius: 1.11vh;
            margin: 1.02vh auto 0;
          }
        `);
      }
    },
    addNewInterfaces: {
      data: {
        hudContainer: null,
        isNewHudAdded: false,
        isNewSpeedometerAdded: false,
        callBacks: []
      },

      addEventOnChangeHudInfo(n) {
        if (i.addNewInterfaces.data.callBacks.length === 0) {
          const n = JSON.parse(JSON.stringify(window.interface("Hud").info));

          window.interface("Hud").info = new Proxy(n, {
            set(n, e, o) {
              try {
                i.addNewInterfaces.data.callBacks.forEach((n) => n(e, o));
              } catch (n) {
                console.error(n);
              }
              return Reflect.set(n, e, o);
            }
          });
        }

        i.addNewInterfaces.data.callBacks.push(n);
      },

      addHudMethods(n) {
        for (const [e, o] of Object.entries(n)) {
          window.interface("Hud")[e] = (...n) => {
            o(...n);
          };
        }
      },

      addNewHud(n, e, o) {
        if (i.addNewInterfaces.data.isNewHudAdded) return;

        i.utils.createStyles(
          "body #app .hud-radmir-info {display: none}",
          "ModsLoaderAddNewHud"
        );

        const a = document.createElement("div");

        try {
          i.addNewInterfaces.addEventOnChangeHudInfo(o);

          i.addNewInterfaces.addHudMethods({
            showGreenZoneTab: () => o("showGreenZoneTab"),
            hideGreenZoneTab: () => o("hideGreenZoneTab"),
            setBonus: (n) => {
              o("setBonus", n);
              window.interface("Hud").bonus = n;
            },
            setServer: (n) => {
              o("setServer", n);
              window.interface("Hud").server = n;
            },
            setHelloween: (n) => {
              o("setHelloween", false);
              window.interface("Hud").isHelloween = false;
            },
            setNewYear: (n) => {
              o("setNewYear", false);
              window.interface("Hud").isNewYear = false;
            },
            manualHideHud: () => {
              if (document.querySelector(".mods-loader-hud_container"))
                document.querySelector(".mods-loader-hud_container").classList.add("hud-iface-hidden");
              if (document.querySelector(".mods-loader_screen-time"))
                document.querySelector(".mods-loader_screen-time").classList.add("hud-iface-hidden");
              window.interface("Hud").hudIsManuallyHidden = true;
            },
            manualShowHud: () => {
              if (document.querySelector(".mods-loader-hud_container"))
                document.querySelector(".mods-loader-hud_container").classList.remove("hud-iface-hidden");
              if (document.querySelector(".mods-loader_screen-time"))
                document.querySelector(".mods-loader_screen-time").classList.remove("hud-iface-hidden");
              window.interface("Hud").hudIsManuallyHidden = false;
              window.interface("Hud").chatIsManuallyHidden = false;
            }
          });

          a.className = e;
          a.innerHTML = n;
          i.addNewInterfaces.data.hudContainer.appendChild(a);
          i.addNewInterfaces.data.isNewHudAdded = true;

          i.logger.createLog("ModsLoader", "(info) Added new hud");
        } catch (n) {
          i.logger.createLog(
            "ModsLoader",
            `(error) Error adding a new hud --> ${n}...`
          );
        }

        return a;
      },

      addNewSpeedometer(n, e, o) {
        if (i.addNewInterfaces.data.isNewSpeedometerAdded) return;

        i.utils.createStyles(
          "body #app .hud-radmir-speedometer {display: none}",
          "ModsLoaderAddNewSpeedometer"
        );

        const a = document.createElement("div");

        try {
          const t = JSON.parse(JSON.stringify(window.interface("Hud").speedometer));

          window.interface("Hud").speedometer = new Proxy(t, {
            set(n, e, a) {
              o(e, a);
              return Reflect.set(n, e, a);
            }
          });

          i.addNewInterfaces.addHudMethods({
            showTachometer: () => {
              o("tachometer-show", 1);
            },
            hideTachometer: () => {
              o("tachometer-show", 0);
            },
            setTurnLightStatus: (n, e) => {
              o(n ? "right" : "left", e);
            }
          });

          const r = JSON.parse(JSON.stringify(window.interface("Hud").speedometer.params));

          window.interface("Hud").speedometer.params = new Proxy(r, {
            set(n, e, a) {
              o(e, a);
              return Reflect.set(n, e, a);
            }
          });

          a.className = e;
          a.innerHTML = n;
          i.addNewInterfaces.data.hudContainer.appendChild(a);
          i.addNewInterfaces.data.isNewSpeedometerAdded = true;

          i.logger.createLog("ModsLoader", "(info) Added new speedometer");
        } catch (n) {
          i.logger.createLog(
            "ModsLoader",
            `(error) Error adding a new speedometer --> ${n}...`
          );
        }

        return a;
      },

      init() {
        i.addNewInterfaces.data.hudContainer = document.createElement("div");
        i.addNewInterfaces.data.hudContainer.classList.add("mods-loader-hud_container");
        document.body.appendChild(i.addNewInterfaces.data.hudContainer);

        i.utils.createStyles(
          ".mods-loader-hud_container {height:100vh;width:100vw;position:absolute;top:0;left:0;z-index:-1}",
          "ModsLoaderHudContainer"
        );

        i.logger.createLog("ModsLoader", "(info) Hud container created");
      }
    },
    logger: {
      logsData: { scriptLogs: [] },

      getLogByScriptName(n) {
        return this.logsData.scriptLogs.filter((e) => n === e.scriptName)[0];
      },

      createLog(n, ...e) {
        if (e[0].includes("(error)")) {
          if (!i.utils.isGame()) console.error("[" + n + "]", ...e);
          e = "{FF6A00}[" + i.utils.getTimeStamp() + "] " + e + "<n>";
        } else if (e[0].includes("(warning)")) {
          if (!i.utils.isGame()) console.warn("[" + n + "]", ...e);
          e = "{E58D09}[" + i.utils.getTimeStamp() + "] " + e + "<n>";
        } else {
          if (!i.utils.isGame()) console.log("[" + n + "]", ...e);
          e = "{FFFFFF}[" + i.utils.getTimeStamp() + "] " + e + "<n>";
        }

        let o = this.getLogByScriptName(n);

        if (o != null) {
          if (o) o.logs += e;
        } else {
          this.logsData.scriptLogs.push({ scriptName: n, logs: e });
        }
      },

      showLogDialog() {
        let n = "";
        this.logsData.scriptLogs.forEach((e) => (n += e.scriptName + "<n>"));

        function e() {
          setTimeout(() => i.logger.showLogDialog(), 100);
        }

        i.game.interface.createDialog(
          2,
          "Логи",
          "",
          "Выбрать",
          "Закрыть",
          n,
          function (n) {
            let o = i.logger.getLogByScriptName(n);

            setTimeout(() => {
              i.game.interface.createDialog(0, o.scriptName, "", "", "Закрыть", o.logs, () => {}, e);
            }, 100);

            setTimeout(() => {
              let n = document.body.getElementsByClassName("window__content")[0];
              n.style.overflowY = "auto";
              n.style.maxHeight = "60vh";
            }, 250);
          }
        );
      },

      init() {
        document.addEventListener("keydown", (n) => {
          if (!n.repeat)
            if (n.ctrlKey && n.shiftKey && n.keyCode === 122) this.showLogDialog();
        });

        i.logger.createLog("ModsLoader", "(info) [logs] Key handler registered...");
      }
    },
    async init() {
      try {
        await i.events.init();
        i.logger.init();
        i.notification.init();
        i.phoneApps.init();
        i.openInterfaceOptions.init();
        i.runtime.setHooks();
        i.game.init();
        i.addNewInterfaces.init();

        i.utils.createStyles(
          `
          @font-face {
            font-family: 'GothamPro Black';
            src: url('${r("GothamPro/black.ttf")}') format('truetype');
            font-weight: 900;
            font-style: normal;
          }
          @font-face {
            font-family: 'GothamPro Bold';
            src: url('${r("GothamPro/bold.ttf")}') format('truetype');
            font-weight: 700;
            font-style: normal;
          }
          @font-face {
            font-family: 'GothamPro Black Italic';
            src: url('${r("GothamPro/blackItalic.ttf")}') format('truetype');
            font-weight: 900;
            font-style: italic;
          }
          @font-face {
            font-family: 'GothamPro Light Italic';
            src: url('${r("GothamPro/lightItalic.ttf")}') format('truetype');
            font-weight: 300;
            font-style: italic;
          }
          @font-face {
            font-family: 'GothamPro Light';
            src: url('${r("GothamPro/gothampro_light.ttf")}') format('truetype');
            font-weight: 300;
            font-style: normal;
          }
          @font-face {
            font-family: 'GothamPro Regular';
            src: url('${r("GothamPro/gothampro.ttf")}') format('truetype');
            font-weight: 400;
            font-style: normal;
          }
          @font-face {
            font-family: 'GothamPro Italic';
            src: url('${r("GothamPro/gothampro_italic.ttf")}') format('truetype');
            font-weight: 400;
            font-style: italic;
          }
          @font-face {
            font-family: 'GothamPro Medium';
            src: url('${r("GothamPro/gothampro_medium.ttf")}') format('truetype');
            font-weight: 500;
            font-style: normal;
          }
          @font-face {
            font-family: 'GothamPro Medium Italic';
            src: url('${r("GothamPro/gothampro_mediumitalic.ttf")}') format('truetype');
            font-weight: 500;
            font-style: italic;
          }
          @font-face {
            font-family: 'GothamPro Bold Italic';
            src: url('${r("GothamPro/gothampro_bolditalic.ttf")}') format('truetype');
            font-weight: 700;
            font-style: italic;
          }
          .hud-iface-hidden {
            opacity: 0;
            pointer-events: none;
            visibility: hidden;
            z-index: -1;
          }
          `,
          "ModsLoaderFonts"
        );

        i.exchange.emit("ModsLoader:Initialized");
      } catch (n) {
        i.logger.createLog("ModsLoader", `(error) [init] Failed init: ${n}`);
      }
    }
  };

  (() => {
    const n = setInterval(() => {
      if (
        typeof window?.interface === "function" &&
        window?.interface?.("Hud")?.info
      ) {
        clearInterval(n);
        i.init();
      }
    }, 500);
  })();

  (() => {
    var n = {
      67(n) {
        n.exports = ""; 
      },
      79(n) {
        n.exports = ""; 
      },
      128(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PGNpcmNsZSBjeD0iOSIgY3k9IjE1IiByPSI1Ii8+PGNpcmNsZSBjeD0iMTciIGN5PSI4IiByPSIzLjUwMCIvPjxjaXJjbGUgY3g9IjgiIGN5PSI1IiByPSIyIi8+PC9zdmc+"; 
      },
      145(n, e, o) {
        var a = o(601),
            t = o(314),
            r = o(417),
            i = o(67),
            d = o(446),
            p = o(309),
            s = o(670),
            l = o(281),
            c = o(887),
            h = o(79),
            f = o(652),
            b = t(a),
            g = r(i),
            v = r(d),
            A = r(p),
            u = r(s),
            y = r(l),
            m = r(c),
            w = r(h),
            z = r(f);

        b.push([
          n.id,
          `
          .twenty-six * {
            transition: all 0.25s ease;
          }

          #app .vignette {
            display: none
          }

          .twenty-six {
            width: 100vw;
            height: 100vh;
            font-family: 'SF Pro' !important;
            color: #fff !important;
          }

          .hud-top {
            position: absolute;
            top: 1.8519vh;
            right: 1.8519vh;
            transform-origin: top right;
            display: flex;
            flex-direction: column;
            align-items: flex-end;
          }

          .hud-top::before {
            content: "";
            display: block;
            width: 80vh;
            height: 50.5vh;
            background: url(${g}) no-repeat center / cover;
            position: absolute;
            top: -1.8519vh;
            right: -1.8519vh;
            z-index: -1;
            transform-origin: top right;
            opacity: .8;
          }

          .hud-top .server {
            margin-bottom: 1.3vh;
          }

          .bonus {
            font-weight: 500;
            margin-right: 1vh !important;
          }

          .bonus,
          .server-value,
          .hud-top .money .icon,
          .hud-top .player-id .icon {
            width: 2.95vh !important;
            font-size: 1.4vh;
            color: #ffffff73;
            letter-spacing: -.05vh;
          }

          .server-value {
            width: 3vh;
            height: 3vh;
            font-size: 1.55vh;
            font-weight: 500;
            margin-right: 0 !important;
            margin-left: 1vh;
          }

          .server-text {
            font-family: 'SF Rounded' !important;
            font-size: 2.7vh;
            font-weight: 300;
            text-shadow: 0 .2vh .5vh #000;
            letter-spacing: -.05vh;
            color: #fffe;
            display: flex;
            align-items: center;
          }

          .server-text span {
            font-weight: 500;
            color: #fff;
          }

          .hud-top .server,
          .hud-top .main-data,
          .hud-top .money,
          .hud-top .weapon,
          .hud-top .weapon-ammo .value,
          .hud-top .item {
            display: flex;
            align-items: center;
          }

          .hud-top .main-data {
            margin-bottom: 3vh;
          }

          .hud-top .main-data .item {
            font-size: 1.6vh;
            text-shadow: 0 .2vh .5vh #0007;
            margin-right: 1.2vh;
          }

          .hud-top .main-data .time-date {
            margin-right: 0;
          }

          .hud-top .main-data .time-date .time {
            margin-right: .5vh;
          }

          .hud-top .time-date .icon {
            background: url(${v}) center / 1.6vh no-repeat, linear-gradient(#ffffff12, #99999912)
          }

          .hud-top .server-online .icon {
            background: url(${A}) center / 1.6vh no-repeat, linear-gradient(#ffffff12, #99999912)
          }

          .hud-top .weapon-name .icon {
            background: url(${u}) center / 2vh no-repeat, linear-gradient(#ffffff12, #99999912)
          }

          .hud-top .weapon-ammo .icon {
            background: url(${y}) center / 1.6vh no-repeat, linear-gradient(#ffffff12, #99999912)
          }

          .hud-top .server-online .value,
          .hud-top .player-id .value {
            width: 2.5vh;
            text-align: center;
          }

          .twenty-six .icon,
          .twenty-six .bonus,
          .twenty-six .server-value {
            position: relative;
            width: 2.85vh;
            height: 2.7vh;
            border-radius: .7vh;
            background: linear-gradient(#ffffff24, #99999924);
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 0 1.5vh 0 #0004;
            border: .1vh solid #fff3;
            margin-right: .7vh;
          }

          .hud-top .main-data {
            flex-direction: row-reverse;
          }

          .hud-top .date,
          .hud-top .totalAmmo {
            font-size: 1.2vh;
            color: #fff8;
          }

          .hud-top .weapon-ammo .value {
            align-items: flex-end;
          }

          .hud-top .weapon-ammo .value .ammoInClip {
            line-height: .9;
          }

          .hud-top .money .value {
            font-size: 2.1vh;
            text-shadow: 0 .2vh .5vh #0009;
          }

          .hud-top .money .icon {
            width: 3vh;
            height: 3vh;
            font-family: 'SF Rounded' !important;
            font-size: 2vh;
            margin-right: 0 !important;
            margin-left: 1vh;
          }

          .hud-top .player-id .icon {
            font-size: 1.7vh;
          }

          #app .immortality-progress-bar .immortality-progress-bar__icon {
            left: 0;
            bottom: -.2vh;
            z-index: 1000;
          }

          #app .hud-radmir-radar {
            overflow: hidden;
            width: 25vh;
            height: 25vh;
            bottom: 3.2vh;
            left: 3.4vh;
            display: flex;
            align-items: center;
            justify-content: center;
            border: .6vh solid rgba(255, 255, 255, 0.25);
            border-radius: 1.5vh;
            transform: scale3d(.852, .852, 1);
            transform-origin: 0% 100% 0px
          }

          #app .hud-hassle-map,
          #app .hud-hassle-map .map-mask,
          #app .hud-radmir-radar__radar {
            border-radius: 0
          }

          #app .hud-hassle-map>img,
          #app .hud-radmir-radar__radar>img {
            display: none
          }

          #app .hud-hassle-map .map-mask {
            height: 177% !important;
            width: 177% !important
          }

          #app .hud-radmir-wanted {
            display: none
          }

          .radar {
            width: 21.6vh;
            height: 21.6vh;
          }

          .hud-bottom {
            position: absolute;
            bottom: 3.1vh;
            left: 3.4vh;
            transform-origin: bottom left;
            transition: all .35s ease;
            display: flex;
            align-items: flex-start;
            justify-content: flex-start;
            flex-direction: column;
          }

          .hud-bottom::before {
            content: "";
            display: block;
            width: 80vh;
            height: 60vh;
            background: url(${m}) no-repeat center / cover;
            position: absolute;
            bottom: -3.1vh;
            left: -3.4vh;
            z-index: -1;
            transform-origin: top right;
          }

          .hud-bottom__wrapper {
            display: flex;
            align-items: center;
          }

          .hud-bottom__data {
            height: 21.6vh;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            margin-left: 1vh;
          }

          .advanced-params {
            display: flex;
            align-items: center;
            margin-bottom: 0.7vh;
          }

          .param,
          .hud-bottom__wanted {
            width: 7.4vh;
            padding: .4vh .7vh;
            border-radius: 1vh;
            background: linear-gradient(#ffffff36, #99999936);
            box-shadow: 0 0 1.5vh 0 #0005;
            border: .1vh solid #fff3;
            display: flex;
            align-items: center;
          }

          .param.danger {
            background: linear-gradient(#ff8b8b24, #ff000024) !important;
            border: .1vh solid #ff000033 !important;
          }

          .param.danger .param-value {
            color: #ff3030;
          }

          .param.danger .param-icon {
            filter: hue-rotate(45deg);
          }

          .param-icon {
            width: 1.8vh;
            height: 1.8vh;
            margin-right: .5vh;
          }

          .param-value {
            width: 3.2vh;
            font-size: 1.8vh;
            text-shadow: 0 .2vh .5vh #0007;
            text-align: center;
            font-weight: 500;
            letter-spacing: -.05vh;
          }

          .twenty-six .freeze {
            margin-right: 1vh;
          }

          .hud-bottom__data .param {
            margin-bottom: 1vh;
          }

          .safe-zone {
            width: 21.1vh;
            padding: .9vh 0;
            padding-left: 1.1vh;
            border-radius: 1vh;
            background: #4981187a;
            border: .1vh solid #6fce1c8d;
            display: flex;
            align-items: center;
            margin-bottom: 0.7vh;
          }

          .safe-zone {
            position: relative;
            opacity: 0;
            transform: translateY(1.5vh) scale(0.95);
            filter: blur(6px);
            transition: opacity 0.35s ease, transform 0.35s cubic-bezier(.2, .8, .2, 1), filter 0.35s ease, box-shadow 0.35s ease;
          }

          .safe-zone.is-active {
            opacity: 1;
            transform: translateY(0) scale(1);
            filter: blur(0);
          }

          .zone-icon {
            width: 2.2vh;
            height: 2.2vh;
            margin-right: .7vh;
          }

          .safe-zone .zone-text {
            font-family: 'SF Rounded';
            font-size: 1.55vh;
            color: #19F520;
            text-shadow: 0 .2vh .5vh #0007;
            letter-spacing: -.05vh;
            font-weight: 500;
          }

          .hud-bottom__wanted {
            width: auto;
            background: linear-gradient(#ffffff24, #99999924);
            padding: .7vh 1.2vh;
          }

          .hud-bottom__wanted {
            opacity: 0;
            filter: blur(4px);
            transition: opacity 0.28s ease, filter 0.28s cubic-bezier(.2, .8, .2, 1);
          }

          .hud-bottom__wanted.is-active {
            opacity: 1;
            filter: blur(0);
          }

          .wanted-row {
            display: flex;
            align-items: center;
            flex-direction: row-reverse;
          }

          .hud-bottom__wanted .star {
            width: 2vh;
            height: 2vh;
            margin-right: .6vh;
            transition: .3s ease;
          }

          .hud-bottom__wanted .star.wanted-inactive {
            opacity: .3;
          }

          .hud-bottom__wanted .star:first-child {
            margin-right: 0;
          }

          .SEVER-speedometer {
            width: 100vw;
            height: 100vh;
            position: absolute;
            top: 0;
            left: 0;
            transition: all .4s ease;
          }

          .ts-speedometer {
            height: 7vh;
            font-family: 'SF Pro' !important;
            color: #fff;
            position: absolute;
            right: 1.3vw;
            bottom: 2.5vh;
            transform-origin: bottom right;
            display: flex;
            align-items: center;
          }

          .ts-speedometer::before {
            content: "";
            display: block;
            width: 90vh;
            height: 50.5vh;
            background: url(${w}) no-repeat center / cover;
            position: absolute;
            bottom: -2.5vh;
            right: -1.3vw;
            z-index: -1;
            transform-origin: top right;
            opacity: .8;
          }

          .ts-speedometer,
          .speed-wrapper {
            border-radius: 1.5vh;
            background: linear-gradient(#ffffff12, #99999912);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff3;
          }

          .speed-wrapper {
            width: 23vh;
            height: 7vh;
            padding: .7vh;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
          }

          .speed-value {
            width: 9.5vh;
            display: flex;
            flex-direction: column;
            align-items: center;
          }

          .speed-value .value {
            font-size: 4vh;
            font-weight: 500;
            text-shadow: 0 .2vh .5vh #0007;
            letter-spacing: -.15vh;
            line-height: .9;
          }

          .speed-value .label {
            font-weight: 400;
            color: #ffffff70;
          }

          .indicators,
          .turns,
          .speed-data,
          .speed-mileage,
          .speed-fuel,
          .speed-wash {
            display: flex;
            align-items: center;
          }

          .speed-wrapper-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
          }

          .ts-speedometer .turn {
            width: 2.2vh;
            height: 2.2vh;
            border-radius: 50%;
            background-color: #ffffff41;
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: .4;
          }

          .ts-speedometer .turn.active {
            animation: turnSmooth 1.2s ease-in-out infinite;
          }

          @keyframes turnSmooth {
            0% { opacity: .4; }
            15% { opacity: 1; }
            45% { opacity: 1; }
            60% { opacity: .4; }
            100% { opacity: .4; }
          }

          .ts-speedometer .turn:first-child {
            margin-right: .5vh;
          }

          .ts-speedometer .turn img {
            width: 1vh;
            height: 1vh;
          }

          .ts-speedometer .turn:last-child img {
            transform: rotate(180deg);
          }

          .indicators div,
          .fuel-icon,
          .wash-icon {
            width: 2.2vh;
            height: 2.2vh;
            border-radius: 50%;
            background-color: #ffffff21;
            margin-right: .5vh;
            display: flex;
            align-items: center;
            justify-content: center;
          }

          .indicators div.active svg {
            opacity: 1;
          }

          .indicators svg {
            width: 1.3vh;
            height: 1.3vh;
            opacity: .4;
          }

          .ts-speedometer .rem {
            margin-right: 0;
          }

          .fuel-icon svg,
          .wash-icon svg {
            width: 1.2vh;
            height: 1.4vh;
          }

          .speed-fuel {
            margin-right: 1vh;
          }

          .fuel-value,
          .wash-value,
          .speed-mileage {
            text-shadow: 0 .2vh .5vh #0007;
            color: #fff9;
            display: flex;
            align-items: flex-end;
            font-weight: 500;
          }

          .fuel-value span,
          .wash-value span,
          .speed-mileage span {
            font-size: 1.4vh;
            color: #fff;
            margin-right: .1vh;
            font-weight: 600;
            line-height: 1.1;
          }

          .speed-fuel.danger .fuel-icon,
          .speed-wash.danger .wash-icon {
            background-color: #ff7e7e21;
          }

          .speed-fuel.danger .fuel-icon svg path,
          .speed-wash.danger .wash-icon svg path {
            fill: #ff4646;
          }

          .speed-fuel.danger .fuel-value span,
          .speed-wash.danger .wash-value span {
            color: #ff4646;
          }

          .speed-fuel.danger .fuel-value,
          .speed-wash.danger .wash-value {
            color: #ff464688;
          }

          #app .authorization {
            padding: 0;
            background: url(${z}) no-repeat;
            background-size: 20%;
            background-position: 1% 97%;
            font-family: 'SF Pro' !important;
          }

          #app .authorization::before {
            content: "GTA MADE BY СБОРКИ RADMIR RP x UNFORGET COMPANY";
            font-size: 2vh;
            color: #fff;
            font-family: 'SF Pro';
            position: absolute;
            right: 2vh;
            bottom: 2vh;
            font-weight: 700;
            text-shadow: 0 0 .5vh #000;
          }

          #app .login {
            justify-content: center;
            align-items: center;
          }

          #app .login-auth,
          .authorization-field__box {
            background: linear-gradient(#ffffff36, #99999936);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff3;
            border-radius: 2.5vh;
          }

          .authorization-field__box {
            background: linear-gradient(#ffffff24, #99999924);
          }

          #app .login-auth {
            padding: 3vh;
          }

          #app .login-form {
            width: 44vh;
            margin-bottom: 0;
          }

          body #app .login .login-auth .login-form {
            padding: 0;
            background: none !important;
            border: none !important;
            box-shadow: none !important;
            border-radius: 0;
          }

          #app .login-head {
            align-items: center;
            margin-bottom: 2.2vh;
          }

          #app .login-head__subtitle {
            font-size: 0;
            color: transparent;
            line-height: normal;
            opacity: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            margin-bottom: 3.5vh;
          }

          #app .login-head__subtitle::after {
            content: 'Welcome to Liquid Glass GTA';
            display: block;
            font-size: 2.3vh;
            font-style: normal;
            font-weight: 500;
            color: #fff;
          }

          #app .authorization-field__box {
            padding: .5vh 2vh;
            border-bottom: none;
          }

          #app .authorization-field__input-placeholder {
            color: #fff;
            font-size: 1.7vh;
            left: 2vh;
            padding-bottom: 0 !important;
            top: 1vh;
            line-height: normal !important;
          }

          #app .authorization-field__lang {
            right: 1.5vh;
            top: 1vh;
            line-height: normal !important;
            padding-bottom: 0 !important;
            color: #fff !important;
          }

          #app .authorization-field__input {
            border: none !important;
            padding-bottom: 0 !important;
            font-size: 1.8vh !important;
            color: #fff;
            font-family: 'SF Pro';
          }

          #app .login-form__button,
          #app .registration-form__button-background,
          #app .registration-bonuses__button-background {
            border-radius: 1.5vh;
          }

          #app .registration__container {
            padding-bottom: 0;
            justify-content: center;
            align-items: center;
          }

          #app .registration-form,
          #app .registration-personalization,
          #app .registration-bonuses,
          #app .login-form {
            padding: 2vh;
            padding-top: 0;
            background: linear-gradient(#ffffff36, #99999936);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff3;
            border-radius: 2.5vh;
            margin-top: 3vh;
          }

          #app .registration-personalization-switcher {
            margin-top: 3vh;
          }

          #app .registration-personalization-switcher__button:first-child {
            border-radius: 1.5vh 0 0 1.5vh;
          }

          #app .registration-personalization-switcher__button:last-child {
            border-radius: 0 1.5vh 1.5vh 0;
          }

          #app .registration-personalization-item,
          #app .registration-personalization__button {
            border-radius: 1.5vh;
          }

          #app .authorization-field__error {
            font-style: normal;
          }

          #app .registration-bonuses {
            padding-top: 2vh;
          }

          #app .login-code {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
          }

          #app .login-form {
            padding-top: 2vh;
            margin-top: 0;
          }

          #app .registration-form__checkbox {
            border-radius: .5vh;
            border-color: #ffffff40;
            transition: all 0.2s ease;
          }

          .registration-form__checkbox_active {
            background: #fff !important;
            border-color: #fff !important;
            transition: all 0.2s ease;
          }

          #app .login-head__title,
          #app .login-head__username,
          #app .login-form__code:hover,
          #app .login-form__code__timer,
          #app .registration-form__confirm,
          #app .registration__title,
          #app .registration-personalization-switcher__button {
            color: #fff;
          }

          #app .login-head__title:not(.login-head__title_telegram) .login-head-icon,
          .login-head__username .login-head-icon,
          #app .registration__title-icon {
            filter: brightness(5);
          }

          #app .registration-form__button-background,
          #app .registration-personalization-item_active,
          #app .registration-personalization-item:hover,
          #app .registration-bonuses__button-background {
            background: #fff !important;
          }

          #app .registration-personalization-switcher__icon {
            fill: #fff;
          }

          #app .registration-personalization-switcher__icon_active {
            fill: #000;
          }

          #app .login-form__button {
            background: #ffffff1a;
            color: #ffffff40;
            font-family: 'SF Pro' !important;
            font-size: 1.7vh;
            letter-spacing: normal;
          }

          #app .login-form__button_active,
          #app .registration-form__button_active .registration-form__button-background {
            background: #fff !important;
            color: #000 !important;
            box-shadow: #ffffff3d 0vh 0.74vh 5.93vh;
          }

          #app .login-form__suggestion,
          #app .login-form__code {
            color: #fff9;
          }

          #app .login-form-push__slug,
          #app .login-form-push__text {
            color: #fff;
          }

          #app .login-form-push {
            background: #ffffff1a;
          }

          #app .login-form-push:before {
            border-right: 1.11vh solid #fff;
          }

          #app .registration-personalization-switcher__button_active,
          #app .registration-personalization__button {
            background: #fff !important;
            color: #000 !important;
          }

          #app .window::before,
          #app .voice-chat-settings-modal::before {
            content: '';
            width: 105vw;
            height: 110vh;
            background: radial-gradient(90% 100% at 50% 50%, #000d, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .window,
          #app .modal__title {
            font-family: 'SF Pro';
            font-style: normal;
            text-shadow: 0 .2vh 1vh #000d;
          }

          #app .modal__title {
            font-weight: 600;
          }

          #app .modal-container {
            border: none;
          }

          #app .modal__pattern-wrapper {
            display: none;
          }

          #app .modal-container-wrapper {
            box-shadow: none;
            transform: scale(.9);
            border-radius: 3vh;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .window-table__item {
            height: 4.3vh;
            color: #fff;
            border-radius: 3vh;
            background: #ffffff12;
            border: .1vh solid #fff3;
            transition: all 0.2s ease;
          }

          #app .window-table__item:hover {
            border-color: #fffd !important;
          }

          #app .input-field_hoverable:hover {
            background: #5f5f5f7d
          }

          body #app .window .window-table__item.selected {
            background: #fff !important;
            color: #000 !important;
            text-shadow: none;
            transition: .25s
          }

          #app .window-table__col {
            font-size: 1.55vh
          }

          #app .window-table__item.selected .window-table__col {
            text-shadow: none !important;
          }

          #app .window-table__item.selected .window-table__col p {
            color: #000 !important
          }

          #app .modal__title {
            text-transform: none;
          }

          #app .window .window__buttons .widget-wrapper__borders,
          #app .window .window__buttons .hover-wrapper__lignt-container {
            display: none;
          }

          #app .window .window__buttons .controls-button {
            height: 4vh;
          }

          #app .window .window__buttons .controls-button-content {
            background: none;
            box-shadow: none;
          }

          #app .window .window__buttons .controls-button-content:hover {
            background: none;
            box-shadow: none;
          }

          #app .window .window__buttons .controls-button__container-text {
            color: #fff;
            font-style: normal;
            text-transform: none;
            letter-spacing: normal;
            font-family: "SF Pro" !important;
            text-shadow: 0 .2vh .5vh #0006;
          }

          #app .window .window__buttons {
            display: flex;
            align-items: center;
            justify-content: center;
            margin-top: 3.5vh;
            transform: scale(1.2)
          }

          #app .window .window__buttons .controls-button__container {
            position: relative
          }

          #app .window .window__buttons .controls-button {
            position: absolute;
            width: 100%
          }

          #app .window .window__buttons .controls-button-shadow {
            display: none
          }

          #app .window .window__buttons .controls-button--text,
          #app .window .window__buttons .controls-button-background,
          #app .window .window__buttons .controls-button-icon {
            opacity: 0 !important
          }

          #app .window .window__buttons .controls-button__container-text {
            opacity: 0.6;
            background: linear-gradient(#ffffff36, #99999936);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff3;
            border-radius: 2.5vh;
            padding: 1vh 3vh;
            text-shadow: 0 .4vh .65vh #00000080;
            font-weight: 600;
            font-size: 1.6vh;
            letter-spacing: normal;
            transition: all .25s ease;
          }

          #app .window .window__buttons .controls-button__container {
            margin-right: 2.5vh;
          }

          #app .window .window__buttons .controls-button__container:last-child {
            margin-right: 0 !important;
          }

          #app .window .window__buttons .controls-button__container:hover .controls-button__container-text {
            opacity: 1;
          }

          #app .window .window__buttons .controls-button__container_disabled {
            pointer-events: none
          }

          #app .window .window__buttons .controls-button__container_disabled .controls-button__container-text {
            opacity: .25
          }

          #app .window .input-field {
            background: linear-gradient(#ffffff36, #99999936);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff3;
            border-radius: 2.5vh;
          }

          #app .window .input-field input {
            padding: 1vh 2vh;
            font-family: 'SF Pro';
            font-size: 1.8vh;
            text-shadow: 0 .1vh .3vh #000;
          }

          #app .window-text__item,
          #app .window-input__text {
            font-weight: 400;
            text-shadow: 0 .2vh .3vh #0009;
            color: #fff !important;
          }

          #app .window .input-field__placeholder {
            left: 2vh;
          }

          #app .inventory {
            font-family: 'SF Pro';
            background: radial-gradient(100% 170% at 50% 50%, #000d, transparent);
          }

          #app .inventory-container__box:before {
            background-image: none;
          }

          #app .inventory__subtitle {
            font-style: normal;
          }

          #app .inventory__title,
          #app .trade-items__title {
            color: #fff;
          }

          #app .inventory__subtitle,
          #app .trade-items__subtitle {
            color: #fff9;
            font-style: normal;
          }

          #app .inventory-main,
          #app .inventory-extra__container {
            border-radius: 3vh !important;
            background: linear-gradient(#ffffff30, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            padding: 2vh 2.5vh;
            box-shadow: 0 0 6.23vh #00000066;
          }

          #app .inventory-main__before,
          #app .inventory-main__after {
            display: none;
          }

          #app .inventory-player {
            border: none;
          }

          #app .inventory-extra {
            margin-bottom: 0;
          }

          #app .inventory__container {
            justify-content: center;
          }

          #app .inventory-container__box {
            border-radius: 2vh;
            border: 0.1vh solid #ffffff42;
          }

          #app .inventory-container__slot {
            border-radius: 2vh;
          }

          #app .inventory-capacity__bar__fill,
          #app .inventory-wear__bar__fill {
            border-radius: 1vh;
            background: #fff !important;
          }

          #app .inventory-capacity__bar,
          #app .inventory-wear__bar {
            background: #ffffff33;
            border-radius: 1vh;
            width: 100%;
            left: 2vh;
            bottom: 1.4vh;
          }

          #app .inventory-extra__content {
            border: none;
          }

          #app .inventory-container__slot:before {
            border-radius: 2vh;
            border: 0.1vh solid #fff;
            background: radial-gradient(#00000003, #ffffffcc 150%);
          }

          #app .inventory-wear__bar {
            bottom: 0.8vh;
          }

          #app .inventory-action__modal {
            border-radius: 3vh !important;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            padding: 2.5vh;
            border-radius: 1.1vh;
          }

          #app .inventory-input input {
            width: 98%;
            background: linear-gradient(#ffffff24, #99999924);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            padding: 1vh;
            padding-right: 0;
            height: auto;
            border-radius: 1.5vh;
            margin-top: 0.5vh;
            font-family: 'SF Pro';
          }

          #app .inventory-action__title,
          #app .inventory-action__item__name,
          .inventory-action__item__count-value,
          #app .inventory-input input,
          #app .inventory-press-button {
            color: #fff !important;
          }

          #app .inventory-action__item__count,
          #app .inventory-action__property__value-label,
          #app .inventory-input__label {
            color: #fff9 !important;
          }

          #app .inventory-action__item__icon {
            border-radius: 1.5vh;
            background: linear-gradient(177deg, #ffffff40, #ffffff00);
          }

          #app .inventory-press-button {
            border-radius: 5vh;
            background: linear-gradient(#ffffff24, #99999924);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .inventory__controls {
            justify-content: center;
          }

          #app .inventory-container__slot-image,
          #app .inventory-container__count {
            z-index: 1;
          }

          #app .inventory-container__actions {
            border-bottom-left-radius: 0.8vh;
            border-bottom-right-radius: 0.8vh;
            overflow: hidden;
          }

          #app .inventory-container__info:before {
            background: none;
          }

          #app .inventory-player__id {
            background-image: none;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 5vh;
          }

          #app .inventory-container__count__value {
            color: #fff !important;
          }

          body .inventory-container__info {
            font-family: "SF Pro";
          }

          body .inventory-container__info__container {
            border-radius: 3vh !important;
            background: linear-gradient(#ffffff35, #99999940);
            border: .1vh solid #fff5;
            box-shadow: 0 0 4vh 0 #000000c8;
            overflow: hidden;
          }

          body .inventory-container__info__box {
            padding: 2.5vh .5vh 1.7vh;
          }

          body .inventory-container__hint {
            padding: 0 2vh 2.3vh !important;
          }

          body .inventory-container__info__title,
          body .inventory-container__info__count-value,
          body .inventory-item-value__label,
          body .inventory-item-value__value,
          body .inventory-container__property__value,
          body .inventory-container__hint,
          body .inventory-wear__text {
            color: #fff;
          }

          body .inventory-container__info__count {
            color: #ffffff99;
            font-style: normal;
          }

          body .inventory-item-value,
          body .inventory-wear {
            background: linear-gradient(148deg, #ffffff2e -147.33%, #ffffff00 111.74%);
            border-color: #fff2;
            border-radius: 5vh;
            padding: 0 1.5vh !important;
          }

          body .inventory-item-value__label,
          body .inventory-wear__text {
            font-style: normal;
          }

          body .inventory-container__property {
            margin-top: 1.3vh;
          }

          body .inventory-container__property__value-label {
            color: #ffffff99;
            font-style: normal;
          }

          body .inventory-container__property__value {
            font-style: normal;
          }

          body .inventory-container__property__value::before {
            content: '';
            display: block;
            width: 1.3vh;
            height: 1.3vh;
            background: url("") no-repeat center;
            background-size: cover;
            margin-right: .5vh;
            margin-top: .2vh;
          }

          body .inventory-item-value__value img {
            display: none;
          }

          body .inventory-container__hint img {
            display: none;
          }

          body .inventory-container__hint::before {
            content: '';
            display: block;
            width: 1.5vh;
            height: 1.5vh;
            background: url("") no-repeat center;
            background-size: cover;
            margin-right: .5vh;
          }

          body .inventory-container__action {
            color: #fff;
          }

          body .inventory-container__action_drop {
            padding: 1vh 0;
            color: #ea4f3dcc;
          }

          body .inventory-container__action_drop:hover {
            background: #ea4f3dcc !important;
            color: #fff !important;
          }

          body .inventory-container__action:hover {
            background: #fff;
            color: #000;
          }

          body .inventory-wear {
            height: 2.7vw !important;
            overflow: hidden;
          }

          body .inventory-wear__content {
            padding-top: 0.6vh;
          }

          body .inventory-wear__bar {
            left: 1.5vh !important;
            bottom: 1vh !important;
          }

          body .inventory-wear__value svg path {
            fill: #fff;
          }

          body .inventory-wear__value {
            color: #fff;
            font-style: normal;
          }

          #app .inventory-capacity__container {
            border-radius: 2vh;
            padding: 1.5vh 2vh 5vh;
            overflow: hidden;
          }

          #app .inventory-player__name,
          #app .inventory-player__data-col,
          #app .inventory-capacity__label,
          #app .inventory-capacity__value,
          #app .inventory-container__count {
            color: #fff;
            font-style: normal;
          }

          #app .inventory-capacity__text svg path {
            fill: #fff;
          }

          #app .inventory-capacity__text svg {
            margin-top: 0;
          }

          #app .inventory-capacity__label {
            font-size: 1.75vh;
            color: #ffffff;
          }

          #app .inventory-capacity__value__union {
            color: #ffffff99;
          }

          #app .inventory-capacity__value {
            color: #fff;
            font-style: normal;
          }

          #app .inventory-capacity__bar__fill {
            background: #fff;
          }

          #app .trade-items {
            background-image: none;
            font-family: 'SF Pro' !important;
          }

          #app .trade-items__container {
            border-radius: 3vh !important;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            padding: 2.5vh;
          }

          #app .trade-items-main__action {
            border-radius: 1vh;
          }

          #app .trade-items-main__stop,
          #app .trade-items-input {
            border-radius: 1vh;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            color: #fff;
          }

          #app .trade-items-main__action {
            border: .1vh solid #fff3;
          }

          #app .trade-items-main__stop:hover,
          #app .trade-items-main__action_active {
            background: #fff;
            color: #000;
          }

          #app .trade-items-status .trade-items-checkbox {
            margin: 0 0.4vw 0 .7vw !important;
          }

          #app .trade-items-main__stop,
          #app .trade-items-main__action {
            border-radius: 10vh;
          }

          #app .trade-items-exchange__subtitle,
          #app .trade-items-status {
            color: #fff;
          }

          #app .trade-items-status {
            border-radius: 10vh;
          }

          #app .trade-items-input {
            border-radius: 5vh;
            padding-left: 1vh;
          }

          #app .trade-items-input-placeholder {
            color: #fff9;
          }

          #app .trade-items-input input {
            color: #fff;
          }

          #app .player-interaction {
            font-family: "SF Pro"
          }

          #app .player-interaction__container::before {
            display: none
          }

          #app .player-interaction__container::after {
            content: '';
            width: 100vw;
            height: 100vh;
            background: radial-gradient(100% 170% at 50% 50%, #000000db, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .player-interaction__container,
          #app .player-interaction-favorite,
          #app .player-interaction-layer {
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .player-interaction__icon {
            fill: #fff;
          }

          #app .player-interaction__icon_active {
            fill: #000 !important;
          }

          #app .player-interaction__title,
          #app .player-interaction-layer__item {
            font-style: normal;
            color: #fff;
            margin-top: 0.3vh;
            font-weight: 500;
            letter-spacing: normal;
          }

          #app .player-interaction__subtitle {
            font-style: normal;
            color: #fff9;
            font-size: 1.5vh;
          }

          #app .player-interaction__option {
            color: #fff;
            font-style: normal;
            font-weight: 500;
            font-size: 2.5vh;
          }

          #app .player-interaction__title_active {
            color: #000;
          }

          #app .player-interaction-layer__item {
            margin-top: 0;
          }

          #app .fuel {
            font-family: 'SF Pro';
            align-items: center;
          }

          #app .fuel:before {
            content: '';
            width: 105vw;
            height: 110vh;
            background: radial-gradient(90% 100% at 50% 50%, #000, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .fuel .fuel__close,
          #app .fuel__container-before {
            display: none;
          }

          #app .fuel__container {
            width: 33vh;
            margin: 0;
          }

          #app .fuel__title {
            font-size: 2.5vh;
            line-height: 1.1;
            font-weight: 700;
            text-transform: uppercase;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 2.5vh;
            padding: 2vh 2vh;
            text-shadow: 0 0 1.5vh #00000080;
            margin-bottom: 1.5vh;
            text-align: left;
            display: flex;
            flex-direction: column;
          }

          #app .fuel__title::after {
            content: 'Здесь вы можете заправить свой автомобиль';
            font-size: 1.3vh;
            text-transform: none;
            font-weight: 400;
            margin-top: 0.2vh;
            color: #fff9;
          }

          #app .fuel__row:nth-child(3),
          #app .fuel-classification__wrapper {
            padding: 1.4vh 1.5vh;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 2.5vh;
            box-shadow: 0 0 1.5vh 0 #00000093;
            margin-bottom: 1.5vh;
          }

          #app .fuel__row {
            padding: 0;
          }

          #app .fuel-volume {
            margin-top: 1.7vh;
            margin-bottom: 1.1vh;
          }

          #app .fuel__subtitle,
          #app .fuel-classification__subtitle {
            font-style: normal;
            color: #ffffff99;
            text-align: center;
          }

          #app .fuel-volume__wrapper {
            justify-content: center;
          }

          #app .fuel-volume__value {
            line-height: 1;
            color: #ffffff99;
            font-size: 2vh;
            font-weight: 700;
            text-shadow: 0 0 1.5vh #000000a9;
            margin-bottom: .7vh;
          }

          #app .fuel-volume__value_active {
            color: #fff;
          }

          #app .fuel-volume-bar {
            height: 1.5vh;
            border-radius: 10vh;
            background: #fff2;
            box-shadow: 0 0 1.5vh #0000005d;
          }

          #app .fuel-volume-bar__progress {
            background: #ffffff99;
            border-radius: 10vh;
          }

          #app .fuel-volume-bar__progress.fuel-volume-bar__progress_active {
            background: #fff;
          }

          #app .fuel-volume__icon {
            display: none;
          }

          #app .fuel-classification {
            flex-direction: column-reverse;
          }

          #app .fuel-classification__wrapper {
            justify-content: center;
            align-items: center;
          }

          #app .fuel-classification__tank {
            height: 4.56vh;
            transform: translateX(13vh) rotate(90deg);
            width: 3vh;
            margin: 0;
          }

          #app .fuel-tank {
            border: none;
          }

          #app .fuel-tank__volume {
            transform: rotate(-90deg);
            color: #fff;
            font-size: 2vh;
            mix-blend-mode: difference;
          }

          #app .fuel-tank__fill--before,
          #app .fuel-tank__fill--after,
          #app .fuel-classification__column-before,
          .fuel-classification__title,
          #app .fuel-classification__marker {
            display: none;
          }

          #app .fuel__tank-empty,
          #app .fuel-tank {
            width: 3.6vh;
            height: 30.2vh;
            font-style: normal;
            font-size: 0;
            color: transparent;
            border-radius: 10vh;
            background: #ffffff0b;
            border: .15vh solid #99999925;
            backdrop-filter: blur(1vh);
          }

          #app .fuel__tank-empty,
          #app .fuel__tank-empty::before {
            display: flex;
            align-items: center;
            justify-content: center;
            line-height: normal;
            text-align: center;
          }

          #app .fuel__tank-empty::before {
            content: 'ХХЛ';
            transform: rotate(-90deg);
            font-size: 1.8vh;
            color: #fff2;
          }

          #app .fuel-tank__fill {
            background: #fff;
            border-radius: 10vh;
          }

          #app .fuel-classification__content {
            height: 6.2vh;
          }

          #app .fuel-classification__number {
            font-size: 2.3vh;
            margin-top: 0;
            color: #fff;
          }

          #app .fuel-classification__column {
            width: 6.2vh;
            border-radius: 1vh;
            backdrop-filter: blur(1vh);
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 2vh;
            align-items: center;
            justify-content: center;
            padding: 0;
            transition: all 0.2s ease;
          }

          #app .fuel-classification__column:hover {
            border-color: #fffd;
          }

          #app .fuel-classification__column:last-child {
            margin-right: 0;
          }

          #app .fuel-classification__column.fuel-classification__column_active {
            background: #fff;
          }

          #app .fuel-classification__column_active .fuel-classification__number {
            color: #000;
          }

          #app .fuel-button {
            height: 5vh;
            border-radius: 1vh;
            text-shadow: 0 .4vh .65vh #00000080;
            font-family: 'SF Pro' !important;
            font-weight: 600;
            margin-top: 1vh;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 2.5vh;
            padding: 0;
            color: #fff !important;
            display: flex;
            align-items: center;
            justify-content: center;
          }

          #app .trade {
            background: none;
            font-family: 'SF Pro' !important;
          }

          #app .trade::before {
            content: '';
            width: 105vw;
            height: 110vh;
            background: radial-gradient(90% 100% at 50% 50%, #000, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .trade__title {
            font-size: 2.5vh;
            line-height: 1.1;
            font-weight: 700;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 2.5vh;
            padding: 2vh 2vh;
            text-shadow: 0 0 1.5vh #00000080;
            margin-bottom: 0 !important;
            text-align: left;
            display: flex;
            flex-direction: column;
          }

          #app .trade__title::after {
            content: 'Здесь вы можете обменять свои вещи с другим человеком';
            font-size: 1.3vh;
            text-transform: none;
            font-weight: 400;
            margin-top: 0.5vh;
            color: #fff9;
          }

          #app .trade__close {
            justify-content: center;
            right: 4.5vh;
            top: 5vh;
            filter: grayscale(1) brightness(5)
          }

          #app .trade__close img {
            width: 1.5vh;
            height: 1.5vh;
          }

          #app .trade__cards {
            margin-top: 1.2vh;
          }

          #app .trade__card,
          #app .trade__attention,
          body #app .modal[data-v-7808ebb4] {
            padding: 1.4vh 1.5vh;
            background: linear-gradient(#ffffff35, #99999940);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 2vh;
            margin-bottom: 1.5vh;
          }

          body #app .modal[data-v-7808ebb4] {
            background: #0009;
            backdrop-filter: blur(.5vh);
            border: .1vh solid #fff5;
            box-shadow: 0 0 4vh 0 #000000c8;
          }

          #app .trade__card-text {
            color: #fff;
          }

          #app .trade__card-button,
          #app .trade__button,
          #app .modal[data-v-7808ebb4] .modal__button.modal__button_surcharge {
            text-shadow: 0 .4vh .65vh #00000080;
            font-family: 'SF Pro' !important;
            font-weight: 600;
            background: linear-gradient(#ffffff35, #99999940) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 15vh;
            color: #fff !important;
          }

          #app .trade__card-button {
            height: 4.2vh;
            padding: 0 3vh;
            line-height: 4vh;
          }

          #app .trade__card.you .trade__card-button:after {
            background: #fff2 !important;
          }

          #app .trade__attention {
            height: auto;
            margin-top: 0;
          }

          #app .trade__button {
            height: 4.5vh;
            width: 100%;
            opacity: 0.6;
          }

          #app .trade__button .text {
            font-size: 1.5vh;
          }

          #app .trade__button img {
            width: 1.3vh;
            height: 1.3vh;
            filter: drop-shadow(0 0 .5vh #000);
          }

          #app .trade__button:hover {
            box-shadow: none;
            opacity: 1;
          }

          #app .trade__card-text {
            font-weight: 400;
          }

          body #app .modal[data-v-7808ebb4] {
            font-family: 'SF Pro';
            height: auto;
          }

          #app .modal[data-v-7808ebb4] .modal__close img,
          #app .modal[data-v-7808ebb4] .modal__card-image img,
          #app .trade .trade__card-image.player1,
          #app .trade .trade__card-image,
          #app .trade .trade__card-image.noselect,
          #app .trade__card-value.redo img,
          #app .modal[data-v-7808ebb4] .modal__card-image {
            filter: grayscale(1);
          }

          #app .trade__card-value .value {
            color: #fff;
          }

          #app .trade__card-value .value svg {
            fill: #ffffff73;
          }

          #app .modal[data-v-7808ebb4] .modal__cards-container::before {
            display: none;
          }

          #app .modal[data-v-7808ebb4] .modal__card,
          #app .modal[data-v-7808ebb4] .modal__input {
            border-radius: 1vh;
            background: #ffffff0b;
            backdrop-filter: blur(1vh);
            box-shadow: inset 0 0 3vh #ffffff1e;
          }

          #app .modal[data-v-7808ebb4] .modal__card:hover {
            box-shadow: inset 0 0 3vh #ffffff5b;
          }

          #app .modal[data-v-7808ebb4] .modal__title {
            text-align: center;
            text-transform: uppercase;
            font-weight: 700;
            font-size: 1.5vh;
            margin-bottom: 1vh;
          }

          #app .modal[data-v-7808ebb4] .modal__button.modal__button_surcharge {
            margin-top: 1vh;
          }

          #app .st-card::before {
            content: '';
            width: 105vw;
            height: 110vh;
            background: radial-gradient(90% 100% at 50% 50%, #000, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .st-card__container {
            padding: 2.7vh 2.5vh;
          }

          #app .st-card__container,
          #app .st-card__item {
            font-family: 'SF Pro';
            background: linear-gradient(#ffffff35, #99999940) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 3vh;
          }

          #app .st-card__item-image img {
            filter: brightness(5.5);
          }

          #app .st-card__close {
            filter: grayscale(1);
            right: 1.2vh;
            top: 1.2vh;
          }

          #app .stall {
            font-family: 'SF Pro';
          }

          #app .stall:before {
            content: '';
            width: 105vw;
            height: 110vh;
            background: radial-gradient(90% 100% at 50% 50%, #000000, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .stall__container {
            background: none;
            border-radius: 0;
          }

          #app .stall__head,
          #app .stall__head-info {
            border-radius: 10vh;
            background: linear-gradient(#ffffff35, #99999940) !important;
            border: .1vh solid #fff5;
          }

          #app .stall__head-info {
            padding: 1vh 1.5vh;
            color: #fff;
          }

          #app .stall__container {
            height: 48.15vh;
            font-family: "SF Pro" !important;
            background: none;
            border-radius: 1.5vh;
            overflow: visible;
          }

          #app .stall__head {
            height: auto;
            font-size: 2.2vh;
            font-weight: 700;
            background: linear-gradient(#ffffff35, #99999940) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            padding: 2.2vh 2.5vh;
            text-shadow: 0 0 1.5vh #00000080;
            margin-bottom: 1.5vh;
            border-radius: 3vh;
            align-items: flex-end;
          }

          #app .stall__head-owner .text {
            font-weight: 400;
          }

          #app .stall__head-owner img {
            display: none;
          }

          #app .stall__head-info {
            color: #fff;
          }

          #app .stall__close {
            right: 1.5vh;
            top: 1.5vh;
            filter: grayscale(1);
          }

          #app .stall__goods img.particle {
            display: none;
          }

          #app .stall__content {
            height: 100%;
            padding: 0;
          }

          #app .stall__goods {
            height: 100%;
            background: linear-gradient(#ffffff35, #99999940) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 3vh;
          }

          #app .stall__goods-container {
            height: 43.8vh;
            margin: 1vh;
          }

          #app .stall__goods-list__row {
            background: none;
            justify-content: flex-start;
            margin-top: 2vh;
          }

          #app .stall__good .stall__goods-list__row {
            margin-top: 3vh;
          }

          #app .stall__goods-list__row:first-child {
            margin-top: 0;
          }

          #app .stall__goods-list__col {
            width: 13.8vh;
            margin-left: 1.5vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: linear-gradient(#ffffff35, #99999940) !important;
            border: .2vh solid #fff5;
            border-radius: 2.5vh;
            padding: 1.2vh 1vh;
            transition: all 0.2s ease;
          }

          #app .stall__goods-list__col:hover {
            border: .2vh solid #fff;
          }

          #app .stall__goods-list__col:first-child {
            margin-left: .2vh;
          }

          #app .stall__goods-list__col .image,
          #app .stall__good-data .good-image::before,
          #app .stall__good-data .good-image-skin::before {
            height: 10.3vh;
            width: 100%;
          }

          #app .stall__goods-list__col .image .good-image,
          #app .stall__good-data .good-image,
          #app .stall__goods-list__col .image .good-image-skin {
            height: 10.4vh;
            width: 10.4vh;
          }

          #app .stall__goods-list__col .good-price,
          #app .stall__good-data .data .price {
            padding: 0;
            font-family: "SF Pro" !important;
            font-weight: 600;
            color: #fff !important;
            background: none;
            margin-top: 1vh;
          }

          #app .stall__goods-list__col .good-price .text,
          #app .stall__good-data .data .price .text {
            font-size: 1.6vh;
            font-weight: 700;
            text-shadow: 0 0 .6vh #000;
          }

          #app .stall__goods-list__col .good-price img,
          #app .stall__good-data .data .price img {
            width: 1vh;
            filter: grayscale(1) brightness(5) drop-shadow(0 0 .3vh #000);
          }

          #app .scrollable-container-thumb_type_2.scrollable-container-thumb_vertical,
          #app .scrollable-container-thumb_type_3.scrollable-container-thumb_vertical,
          #app .scrollable-container-thumb_type_4.scrollable-container-thumb_vertical,
          #app .scrollable-container-thumb_type_5.scrollable-container-thumb_vertical,
          #app .scrollable-container-thumb_type_6.scrollable-container-thumb_vertical,
          #app .scrollable-container-thumb_type_7.scrollable-container-thumb_vertical,
          #app .scrollable-container-thumb_type_8.scrollable-container-thumb_vertical,
          #app .scrollable-container-thumb_type_4.scrollable-container-thumb_horizontal,
          #app .scrollable-container-thumb_type_4.scrollable-container-thumb_vertical {
            background: #fff;
          }

          #app .stall__back {
            font-size: 1.3vh;
            font-weight: 500;
            color: #fff;
            opacity: 0.4;
          }

          #app .stall__back:hover {
            opacity: 1;
          }

          #app .stall__back img {
            filter: invert(1);
          }

          #app .stall__goods-container.good {
            width: 68.96vh;
            margin: 2vh 1.5vh;
          }

          #app .stall__good-container {
            padding: 0 1.5vh;
          }

          #app .stall__good-data .good-image,
          #app .stall__good-data .good-image-skin {
            width: 12.4vh !important;
            height: 12.4vh !important;
            background-repeat: no-repeat;
            background-position: center center;
            background-size: contain !important;
            position: relative;
          }

          #app .stall__good-data .good-image::before,
          #app .stall__good-data .good-image-skin::before {
            content: '';
            display: block;
            width: 110%;
            height: 110%;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1;
            backdrop-filter: none;
            background: linear-gradient(#ffffff35, #99999940) !important;
            border: .2vh solid #fff5;
            border-radius: 2.5vh;
          }

          #app .stall__good-data .data {
            margin-left: 2.5vh;
          }

          #app .stall__good-data .data .name {
            font-family: "SF Pro";
            color: #fff;
            text-shadow: 0 0 1vh #000;
          }

          #app .stall__good-data .data .price {
            justify-content: center;
            padding: .4vh 2vh;
            margin-top: 1vh;
            background: linear-gradient(#ffffff35, #99999940) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 3vh;
          }

          #app .stall__good-data .data .price .text {
            font-size: 2vh;
            line-height: 1;
          }

          #app .stall__good-data .data .price img {
            width: 1.3vh;
            height: 1.3vh;
            margin-left: 1vh;
          }

          #app .stall__good-data .data .seller {
            font-size: 1.5vh;
            color: #fff;
          }

          #app .stall__good-container .stall__button {
            height: auto;
            text-shadow: 0 .4vh .65vh #00000080;
            font-family: "SF Pro" !important;
            font-weight: 600;
            background: linear-gradient(#ffffff35, #99999940) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            color: #fff !important;
            padding: 1vh 2vh;
            margin-bottom: 5vh;
            border-radius: 10vh;
            transition: all 0.2s ease;
          }

          #app .stall__good-container .stall__button:hover {
            border: .1vh solid #fff;
          }

          #app .stall__good-data .data .amount {
            color: #a7a7a7;
            font-weight: 300;
            margin-top: 0.5vh;
            text-shadow: 0 0 .5vh #000;
          }

          #app .manage__container {
            height: 65vh;
            background: linear-gradient(#ffffff35, #99999940) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 4vh;
            font-family: "SF Pro" !important;
            position: relative;
          }

          #app .manage::before {
            content: '';
            width: 100vw;
            height: 100vh;
            background: radial-gradient(90% 100% at 50% 50%, #000, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .manage__close {
            right: 2vh;
            top: 2vh;
          }

          #app .manage__close svg {
            fill: #fff;
            transition: .2s ease;
          }

          #app .manage-title {
            text-shadow: 0 0 1vh #0009;
          }

          #app .manage__banner {
            font-family: "SF Pro";
            height: auto;
            padding: 2.5vh;
          }

          #app .manage__banner-title {
            font-size: 2.4vh;
            color: #ffffff;
            text-shadow: 0 0 1vh #0009;
          }

          #app .manage__banner-text {
            width: 42vh;
            font-weight: 500 !important;
            color: #fff9;
            margin-top: 1.7vh;
            font-size: 1.5vh;
            text-shadow: 0 0 1vh #0009;
          }

          #app .manage-row,
          #app .manage-card,
          #app .manage__banner,
          #app .manage-item,
          #app .manage-card__stat .selected,
          #app .manage-card__stat .card {
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 3vh;
          }

          #app .manage-row.owner {
            height: 11.5vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            padding: 0 2.6vh;
            margin-top: 1.7vh;
          }

          #app .manage-row.owner .manage-row__text {
            font-size: 3.3vh;
            margin-left: -0.1vh;
            line-height: 3.5vh;
            margin-top: 1vh;
          }

          #app .manage-row.owner .manage-row__title,
          #app .manage-row.stat .manage-row__title {
            font-family: "SF Pro";
          }

          #app .manage-row.owner .manage-row__title {
            font-size: 1.5vh;
          }

          #app .manage-row.stat {
            height: 9.5vh;
            padding: 0 2.5vh;
            align-items: center;
          }

          #app .manage-row.stat .manage-row__text {
            font-size: 2.3vh;
            color: #fff;
            align-items: flex-end;
          }

          #app .manage-row__text-balance {
            font-size: 1.9vh;
            color: #ffffff73;
            line-height: 1;
          }

          #app .manage-row__text-ruble {
            filter: grayscale(1) brightness(4);
            opacity: .3;
            line-height: 1;
          }

          #app .manage-row.stat .stat-level {
            width: 2.1vh;
            height: 2.1vh;
            background: #ffffff0b;
            border: .1vh solid #99999925;
            box-shadow: inset 0 0 3vh #ffffff1e;
            border-radius: 50%;
            font-size: 1.4vh;
            color: #fff;
            margin-right: .5vh;
            align-items: center;
          }

          #app .manage-row.stat .manage-row__text:nth-child(2) {
            line-height: 1;
          }

          #app .manage-row.stat .manage-row__col:nth-child(3) .manage-row__text {
            margin-top: 1vh;
            padding-right: .8vh;
            justify-content: center;
            align-items: flex-end;
            line-height: 2vh;
          }

          #app .manage-row.stat .manage-row__col:nth-child(3) span {
            font-weight: 400;
            font-family: "SF Pro";
            font-size: 1.3vh;
            color: #ffffff99;
          }

          #app .manage-cards {
            height: 13vh;
          }

          #app .manage-card {
            padding: 1vh 2.5vh;
          }

          #app .manage-card__text {
            color: #d5d5d5;
            font-family: "SF Pro";
          }

          #app .manage-card__stat {
            margin-top: 1.5vh;
          }

          #app .manage-card__stat .selected,
          #app .manage-card__stat .card {
            border-radius: 5vh;
            color: #fff;
            line-height: 2.5vh;
          }

          #app .manage-card__stat .card {
            padding: 0 .7vh;
          }

          #app .manage-items-container {
            margin-top: 1vh;
          }

          #app .manage-item {
            box-shadow: none;
            transition: all 0.2s ease
          }

          #app .manage-item:hover {
            border: .1vh solid #fff;
            transform: none;
          }

          #app .manage-item__text {
            font-family: "SF Pro";
          }

          #app .manage-item__image img {
            filter: grayscale(1) brightness(2);
          }

          #app .info-card {
            height: 28vh;
            background: #0009;
            backdrop-filter: blur(.5vh);
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 3vh;
            font-family: 'SF Pro' !important;
            overflow: unset !important;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
          }

          #app .info-card__head img.icon {
            display: none
          }

          #app .info-card__head {
            background: none;
            height: 7vh
          }

          #app .info-card__data-row .text {
            color: #fff9 !important;
          }

          #app .info-card__data {
            position: unset;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 3vh;
            height: 20vh;
            width: 100%;
          }

          #app .info-card .text {
            color: #fff9;
          }

          #app .info-card__head-data .house {
            margin-top: 4vh;
          }

          #app .info-card .params .info-card__data-row {
            margin-top: 1.5vh;
          }

          #app .dice {
            font-family: "SF Pro" !important;
          }

          #app .dice-wrapper::before {
            content: '';
            width: 100vw;
            height: 100vh;
            background: radial-gradient(90% 100% at 50% 50%, #000, transparent);
            position: absolute;
            top: 0;
            left: 0;
            z-index: -1
          }

          #app .dice-queries,
          #app .dice-modal,
          #app .dice-queries__item,
          #app .dice-game,
          #app .dice-game__player-card {
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            border-radius: 3vh;
          }

          #app .dice__close {
            filter: grayscale(1);
          }

          #app .dice__close img {
            height: 2.5vh;
          }

          #app .dice__button,
          #app .dice-players__item {
            padding: 1vh 0;
            border-radius: 10vh;
            font-size: 1.5vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .dice__button {
            height: 5vh;
            padding: 0;
            align-items: center;
            justify-content: center;
            bottom: -.1vh;
          }

          #app .dice__button:hover {
            border: .1vh solid #ffffff9e;
          }

          #app .dice__button img {
            width: 1.3vh;
            height: 1.3vh;
          }

          #app .dice-modal {
            border-radius: 2.5vh;
          }

          #app .dice-modal__content {
            padding: 2vh 0 6vh;
          }

          #app .dice-modal__title {
            font-size: 1.7vh;
            font-weight: 600;
          }

          #app .dice__close-modal--position {
            top: 6.5vh;
          }

          #app .dice-types__item.selected,
          #app .dice-types__item:hover {
            background: #fff !important;
          }

          #app .dice-types__item.selected .name,
          #app .dice-types__item:hover .name {
            color: #000;
          }

          #app .dice-types__item,
          #app .dice-queries__item-player,
          #app .dice-game__player-icon,
          #app .dice-game__player-status--money,
          #app .dice-game__player-status--text {
            border-radius: 10vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .dice-types__item .icon,
          #app .dice-types__item .icon-hover,
          #app .dice-queries__item-title .icon,
          #app .dice-queries__item-player img:first-child {
            display: none;
          }

          #app .dice-types__item .name {
            font-size: 1.5vh;
            color: #fff;
            font-weight: 600;
          }

          #app .dice-types__item .ok {
            filter: grayscale(1) brightness(0);
            width: 2vh;
            height: 2vh;
          }

          #app .dice__input {
            height: 3.5vh;
            padding: .7vh 1.5vh;
            font-family: 'SF Pro';
            background: #ffffff12;
            border: .1vh solid #fff5;
            font-size: 1.5vh;
            border-radius: 5vh;
          }

          #app .dice__input--placeholder {
            font-size: 1.2vh;
            left: 1.6vh;
            font-weight: 500;
            top: 1.85vh
          }

          #app .dice-players__item {
            height: 2.7vh;
            padding: 0 .8vh;
          }

          #app .dice-players__item.selected,
          #app .dice-players__item:hover {
            background: #fff !important;
            color: #000;
          }

          #app .dice-players__item .ok {
            width: 1.2vh;
            height: 1.2vh;
            filter: grayscale(1) brightness(0);
          }

          #app .dice-queries {
            width: 50vh;
          }

          #app .dice-queries__item {
            width: 45vh;
            padding: 2.5vh;
            border-radius: 2.5vh;
            margin-top: 2.22vh;
            box-shadow: none;
          }

          #app .dice-queries__item:first-child {
            margin-top: 0;
          }

          #app .dice-queries__item .dice__button {
            width: 45vh;
            left: -.1vh;
          }

          #app .dice-queries__list-wrapper {
            width: 47.5vh;
            margin-top: 2.5vh;
          }

          #app .dice-queries__item-title .name {
            align-items: center;
            margin-top: 0;
          }

          #app .dice-queries__item.stickmanmode {
            padding-bottom: 8vh !important;
          }

          #app .dice-queries__item-title .name,
          #app .dice-queries__item-title .name.owner,
          #app .dice-queries__item-title .name.owner span {
            font-size: 1.7vh;
            margin-left: 0;
            color: #fff;
          }

          #app .dice-queries__item-bet .text {
            color: #fff9;
            font-weight: 500;
            letter-spacing: .1vh;
            font-size: 1.3vh;
          }

          #app .dice-queries__item-player {
            margin-bottom: 5px;
            margin-right: 5px;
            border-radius: 2.5vh;
            padding: .3vh 1vh;
          }

          #app .dice-queries__item-player .name {
            font-size: 1.3vh;
          }

          #app .dice-queries__item-player .type {
            width: 1.2vh;
            height: 1.2vh;
            filter: brightness(5);
            right: 1.5vh;
          }

          #app .dice-queries__item-players--connect {
            width: 48%;
            padding: 0 2vh;
            border-radius: 5vh;
            background: #fff;
          }

          #app .dice-queries__item-players--connect:hover {
            box-shadow: 0vh 0.56vh 1.85vh #ffffff40;
            transition: all 0.2s ease;
          }

          #app .dice-queries__item-players--connect .text {
            color: #000;
            font-size: 1.3vh;
          }

          #app .dice-queries__item-players--connect img {
            filter: brightness(0);
            width: 1.1vh;
            height: 1.1vh;
          }

          #app .dice-queries__item-bet .value {
            font-size: 2.5vh;
          }

          #app .dice-queries__item-bet .value__icon-chip {
            width: 1.4vh;
            height: 1.4vh;
          }

          #app .dice-game {
            width: 73vh;
          }

          #app .dice-game__money .data {
            margin-left: 0;
          }

          #app .dice-game__money .data .text {
            font-size: 1.3vh;
            font-weight: 500;
            color: #fff7;
            text-shadow: 0 .2vh .5vh #0009;
          }

          #app .dice-game__money .data .value {
            font-size: 2.4vh;
            margin-top: 1vh;
            text-shadow: 0 .2vh .5vh #0009;
          }

          #app .dice-game__money .data .value__icon-chip {
            width: 1.2vh;
            height: 1.2vh;
          }

          #app .dice-game__money__icon-bank {
            display: none;
          }

          #app .dice-game__player-card {
            width: 23vh;
            height: 4.5vh;
            padding: 0 .4vh;
          }

          #app .dice-game__player-icon {
            width: 3.5vh;
            height: 3.5vh;
            font-size: 1.3vh;
          }

          #app .dice-game__player-card img:first-child {
            width: 3.5vh;
            height: 3.5vh;
            filter: grayscale(1) brightness(1.3) opacity(0.8);
            border: .1vh solid #fff3;
            border-radius: 50%;
          }

          #app .dice-game__player-card .name {
            font-size: 1.3vh;
            text-shadow: 0 .2vh .5vh #0009;
            letter-spacing: .05vh;
          }

          #app .dice-game__player-card .type {
            width: 1.11vh;
            height: 1.11vh;
            right: 1.3vh;
            filter: grayscale(1) brightness(5);
          }

          #app .dice-game__player-status--money,
          #app .dice-game__player-status--text {
            height: 4vh;
            width: 11vh;
            font-size: 1.6vh;
            padding: 0;
            text-shadow: 0 .2vh .5vh #0009;
          }

          #app .dice-game__player-status-icon {
            width: 1.3vh;
            height: 1.3vh;
            margin-bottom: 0;
          }

          #app .dice-game__player-status--text {
            color: #fff7;
            padding: 0;
            font-size: 1.4vh;
          }

          #app .dice-game__result-roll .roll-img {
            filter: hue-rotate(292deg);
          }

          #app .dice-game__result-roll .text {
            width: 10vh;
            line-height: 1.2;
            font-size: 1.3vh;
            text-shadow: 0 .2vh .5vh #0009;
          }

          #app .dice-game__block {
            margin-top: 3vh;
          }

          #app .dice-window .dice__title {
            font-weight: 600;
            margin: 0;
            font-size: 2.2vh;
            text-shadow: 0 .2vh .5vh #0009;
          }

          #app .casino-exchange {
            align-items: center;
            font-family: "SF Pro" !important;
            background: none;
          }

          #app .casino-exchange::before {
            content: '';
            width: 100vw;
            height: 100vh;
            background: radial-gradient(90% 100% at 50% 50%, #000, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .casino-exchange__container {
            padding: 2.5vh;
            border-radius: 3vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .casino-exchange__title {
            text-align: left;
            font-size: 2.7vh;
            color: #fff;
            text-shadow: 0 0 .5vh #0009;
            line-height: normal;
          }

          #app .casino-exchange__tabs {
            margin-top: 2.5vh;
          }

          #app .casino-exchange__close {
            display: none;
          }

          #app .casino-exchange__tab.casino-exchange__tab_active {
            background: #fff !important;
            color: #000 !important;
          }

          #app .casino-exchange__tab {
            width: 48.5%;
            border-radius: 1vh;
            font-weight: 700;
            font-size: 1.8vh;
            box-shadow: 0 0 2.5vh #00000070;
            border-radius: 10vh;
            letter-spacing: normal;
            color: #fff !important;
            background: #ffffff0b;
            border: .15vh solid #99999925;
            backdrop-filter: blur(1vh);
          }

          #app .casino-exchange__button {
            border-radius: 2vh;
            font-weight: 700;
            font-size: 1.7vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            color: #fff !important;
            text-shadow: 0 .4vh .65vh #00000080;
            box-shadow: 0 0 2.5vh #00000070;
            transition: all 0.2s ease;
          }

          #app .casino-exchange__button:hover {
            border: .1vh solid #fff;
          }

          #app .casino-exchange__tab:hover {
            background: #ffffff25 !important;
          }

          #app .casino-exchange__tab.casino-exchange__tab_active:hover {
            background: #ffffff !important;
          }

          #app .casino-exchange__tab:first-child {
            margin-right: 1.5vh;
          }

          #app .casino-exchange__items {
            border-radius: 2vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .casino-exchange__item img,
          #app .casino-exchange__label img {
            margin-top: 0;
          }

          #app .casino-exchange__item {
            color: #fff;
            text-shadow: 0 .4vh .65vh #00000080;
          }

          #app .casino-exchange__item-text,
          #app .casino-exchange__label {
            color: #fffc;
            font-style: normal;
          }

          #app .casino-exchange__input {
            border-radius: 5vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            padding: .7vh 0 .7vh 1.3vh;
          }

          #app .casino-exchange__input input {
            color: #fff;
            font-family: "SF Pro";
          }

          #app .admin {
            font-family: "SF Pro" !important;
          }

          #app .admin-panel,
          #app .admin-bottom__data .data-name .id {
            background: #0009;
            backdrop-filter: blur(.5vh);
            border: .1vh solid #fff5;
            box-shadow: 0 0 4vh 0 #000000c8;
            border-radius: 3vh;
          }

          #app .admin-bottom__tabs {
            border-radius: 5vh;
          }

          #app .admin-bottom__tabs {
            height: 6.8vh;
          }

          #app .admin-bottom__tabs .tab {
            font-weight: 500;
            font-size: 1.55vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            color: #fff !important;
            text-shadow: 0 .4vh .65vh #00000080;
            border-radius: 5vh;
            transition: all 0.2s ease;
          }

          #app .admin-bottom__tabs .tab:hover {
            border: .1vh solid #fff;
          }

          #app .admin-menu__item,
          #app .admin-menu__item--overlay {
            border-radius: 5vh;
          }

          #app .admin-menu__item.active,
          #app .admin-menu__item.active:hover {
            background: #fff !important;
          }

          #app .admin-menu__item.active .text,
          #app .admin-menu__item.active:hover .text {
            color: #000 !important;
          }

          #app .admin-menu__item.active img,
          #app .admin-menu__item.active svg,
          #app .admin-menu__item.active:hover img,
          #app .admin-menu__item.active:hover svg {
            fill: #000;
          }

          #app .admin-bottom__data .data-name .id {
            letter-spacing: normal;
            color: #fff !important;
            border-radius: 5vh;
            padding: .5vh 1.1vh;
          }

          #app .admin-bottom__data .button:hover {
            background: #fff !important;
          }

          #app .admin-bottom__data .button:hover svg {
            fill: #000;
          }

          #app .admin-info__head .data-meta {
            color: #fff9;
          }

          #app .admin-bottom__data .data-name,
          .admin-bottom__data .data-date {
            text-shadow: 0 0 1vh #000000a7;
          }

          #app .admin-bottom__data .button,
          #app .admin-bottom__data .data-name .id {
            box-shadow: 0 0 1.5vh #00000070;
          }

          #app .auction {
            font-family: 'SF Pro' !important;
          }

          #app .auction::before {
            content: '';
            width: 100vw;
            height: 100vh;
            background: radial-gradient(150% 150% at 50% 50%, #000, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .auction--container,
          #app .auction-sidebar,
          #app .tab-button,
          #app .auction-lots__card,
          #app .auction-lots__card .card-top__buttons .button,
          #app .auction-modal,
          #app .auction-button {
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .auction-lots__card .card-top__buttons .button {
            background: #fff3;
          }

          #app .auction-lots__card .card-top__buttons .button:hover,
          #app .tab-button:hover,
          #app .tab-button.activeButton {
            background: #fff !important;
          }

          #app .auction-sidebar__item.selected img,
          #app .auction-sidebar__item.selected svg,
          #app .auction-card__icon {
            filter: grayscale(1);
          }

          #app .auction-lots__card .card-top__buttons .button img {
            filter: invert(1);
          }

          #app .auction-lots__card .card-top__buttons .button:hover img {
            filter: invert(0) !important;
          }

          #app .auction--container {
            padding: 2.5vh;
          }

          #app .auction--container,
          #app .auction-lots__card,
          #app .auction-lots__card--overlay,
          #app .auction-modal {
            border-radius: 3vh;
          }

          #app .auction-sidebar,
          #app .tab-button {
            border-radius: 5vh;
          }

          #app .auction_with-hover .auction-close:hover svg,
          #app .auction_with-hover .auction-paginate .button:hover svg {
            fill: #000;
          }

          #app .auction-title .text {
            margin: 0;
            margin-top: 1.2vh;
            font-weight: 400;
            font-size: 1.7vh;
          }

          #app .auction-title {
            display: flex;
            flex-direction: column;
            align-items: flex-start;
            font-weight: 600;
            font-size: 2.3vh;
          }

          #app .auction-button {
            height: 4.5vh;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 10vh;
            color: #fff;
            transition: all .25s ease;
          }

          #app .auction-button:hover {
            border-color: #fff;
          }

          #app .auction-button,
          #app .auction-button__text {
            font-size: 1.55vh;
          }

          #app .auction-button__text {
            height: auto;
          }

          #app .auction-modal {
            padding: 2.5vh;
          }

          #app .auction_with-hover .auction-lots__card .card-top__buttons .button:first-child:hover svg,
          #app .auction_with-hover .auction-lots__card .card-top__buttons .button:nth-child(2):hover svg {
            fill: #000 !important;
          }

          #app .auction-create-lot__row .auction-col input {
            font-family: 'SF Pro';
          }

          #app .radmir-chat-input__input {
            padding: 0 1vh;
            padding-left: 1.5vh;
            border-radius: 5vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .radmir-chat-input__input input {
            color: #fff !important;
            font-family: "SF Pro"
          }

          #app .radmir-chat-input__input-lang {
            height: 100%;
            color: #fff !important;
            border-left: .1vh solid #ffffff4d;
            font-family: 'SF Pro';
            font-size: 1.7vh;
            font-weight: 600;
            line-height: 1;
          }

          #app .radmir-chat-hints__item {
            border-radius: 2vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            font-family: "SF Pro";
            color: #fff9;
            padding: .2vh 1vh 0;
            transition: all .25s ease;
          }

          #app .radmir-chat-hints__item-overlap {
            color: #fff;
          }

          #app .radmir-chat-hints__item:hover,
          #app .radmir-chat-hints__item_active {
            border-color: #fff;
          }

          #app .radmir-chat-input__hints {
            margin-top: .48vh
          }

          #app .first-person-config>.container {
            border-radius: 3vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            padding: 2vh 2.5vh;
            font-family: 'SF Pro';
          }

          #app .first-person-config::before {
            content: '';
            width: 100vw;
            height: 150vh;
            background: radial-gradient(50% 50% at 50% 50%, #000, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .container__title {
            font-size: 1.7vh;
            border-bottom: .1vh solid #fff5;
            padding-bottom: 1.8vh;
            margin-bottom: 2vh;
          }

          #app .container__subtitle {
            font-size: 1.3vh;
          }

          #app .container__subtitle {
            width: 47%;
            color: #fff;
            font-weight: 600;
            font-size: 1.4vh;
          }

          #app .knob,
          #app .first-person-config .left {
            background: #fff !important;
          }

          #app .first-person-config .right {
            background: #ffffff99 !important;
          }

          #app .checkbox__box-icon {
            filter: grayscale(1) brightness(1.5);
          }

          #app .range__title {
            font-size: 1.2vh;
          }

          #app .report {
            background: radial-gradient(90% 100% at 50% 50%, #000, transparent);
          }

          #app .report__content {
            padding: 2.5vh;
            font-family: 'SF Pro' !important;
          }

          #app .report-button,
          #app .report__content,
          #app .report-right,
          #app .report-popularity__search,
          #app .report-appeal__item,
          #app .report-modal__row--textarea textarea,
          #app .report-modal__categories .button,
          #app .report-modal__button {
            border-radius: 5vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            transition: all 0.2s ease;
          }

          #app .report-button--overlay {
            display: none;
          }

          #app .report__content,
          #app .report-right {
            border-radius: 3vh;
          }

          #app .report-button:hover {
            border: .1vh solid #fff;
          }

          #app .report-appeal__item {
            border-radius: 2.5vh;
            box-shadow: none;
            transition: all 0.2s ease;
          }

          #app .report-appeal__item:hover {
            border-color: #fff !important;
            background: #fff !important;
          }

          #app .report-appeal__item .data-avatar {
            filter: grayscale(1);
          }

          #app .report-appeal__item:hover .data-meta .name,
          #app .report-appeal__item:hover .data-meta .online,
          #app .report-appeal__item:hover .text,
          #app .report-appeal__item:hover .data-time {
            color: #000 !important;
          }

          #app .report-modal__row--textarea textarea {
            border-radius: 2vh;
          }

          #app .report-modal__categories .button {
            border: .2vh solid #fff5;
            padding: 0 1.2vh;
            transition: all 0.2s ease;
          }

          #app .report-modal__categories .button.active,
          #app .report-modal__categories .button:hover {
            border-color: #fff;
            transition: all 0.2s ease;
          }

          #app .report-modal__button.enable {
            background: #fff !important;
            color: #000 !important;
          }

          #app .report-modal--title {
            padding: 1.8vh 2vh;
            font-size: 1.5vh;
            font-weight: 500;
          }

          #app .report-button {
            font-size: 1.4vh;
          }

          #app .report-popularity__search input {
            font-family: 'SF Pro';
          }

          #app .game-text--background {
            display: none;
          }

          #app .game-text--content::before {
            content: '';
            width: 40vw;
            height: 40vh;
            background: radial-gradient(50% 50% at 50% 50%, rgba(0, 0, 0, 0.732), transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .game-text--content {
            padding: 1.3vh 5vh;
            border-radius: 10vh;
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
          }

          #app .game-text--data .title {
            font-family: "SF Pro";
            text-shadow: 0 0 2.5vh #000000 !important;
          }

          #app .game-text--data .title div {
            font-size: 2.3vh !important;
          }

          #app .quests-progress-info-mark-button__control {
            height: 1.5vh;
          }

          #app .capture-table {
            background: linear-gradient(#ffffff99, #99999999) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff;
            border-radius: 10vh;
            transform: scale(.9);
            bottom: 4vh;
            z-index: 4;
            padding: 1vh 1vh
          }

          #app .capture-table::before {
            content: '';
            width: 70vw;
            height: 50vh;
            background: radial-gradient(50% 50% at 50% 50%, #000d, transparent);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: -1
          }

          #app .capture-table__col-kills,
          #app .capture-table__col-kills.my {
            width: 5vh !important;
            height: 5vh !important;
          }

          #app .capture-table__col-kills,
          #app .capture-table__col-kills.my,
          #app .capture-table__timer {
            background: linear-gradient(#ffffff24, #99999924) !important;
            box-shadow: 0 0 3vh 0 #0004;
            border: .1vh solid #fff5;
            color: #fff;
            font-style: normal;
            font-weight: 500;
            font-size: 2.4vh;
            font-family: 'SF Pro';
            border-radius: 10vh
          }

          #app .capture-table__timer {
            width: 10vh;
            height: 5vh
          }

          #app .capture-table__col-kills {
            margin: 0 0 0 1.3vh;
            width: 3.5vh;
            height: 3.5vh
          }

          #app .capture-table__col .name {
            font-family: 'SF Pro';
            font-style: normal;
            font-weight: 500;
            text-transform: none
          }

          #app .capture-table__col-kills.my {
            margin-right: 1.3vh;
            margin-left: 0 !important
          }

          body.second-color .twenty-six .icon,
          body.second-color .bonus,
          body.second-color .server-value,
          body.second-color #app .login-auth,
          body.second-color #app .authorization-field__box,
          body.second-color #app .registration-form,
          body.second-color #app .registration-personalization,
          body.second-color #app .registration-bonuses,
          body.second-color #app .login-form,
          body.second-color #app .window-table__item,
          body.second-color #app .modal-container-wrapper,
          body.second-color #app .window .input-field,
          body.second-color #app .inventory-main,
          body.second-color #app .inventory-extra__container,
          body.second-color #app .inventory-container__box,
          body.second-color #app .inventory-action__modal,
          body.second-color #app .inventory-player__id,
          body.second-color .inventory-container__info__container,
          body.second-color #app .trade__card,
          body.second-color #app .trade__attention,
          body.second-color #app .trade__button,
          body.second-color #app .trade-items__container,
          body.second-color #app .manage-row,
          body.second-color #app .manage-card,
          body.second-color #app .manage__banner,
          body.second-color #app .manage-item,
          body.second-color #app .manage__container,
          body.second-color #app .stall__goods,
          body.second-color #app .stall__head,
          body.second-color #app .stall__goods-list__col,
          body.second-color #app .stall__good-data .data .price,
          body.second-color #app .auction--container,
          body.second-color #app .auction-lots__card,
          body.second-color #app .auction-modal,
          body.second-color #app .auction-button,
          body.second-color #app .tab-button,
          body.second-color #app .dice-queries,
          body.second-color #app .dice-modal,
          body.second-color #app .dice-game,
          body.second-color #app .dice-game__player-card,
          body.second-color #app .casino-exchange__container,
          body.second-color #app .casino-exchange__items,
          body.second-color #app .casino-exchange__tab,
          body.second-color #app .casino-exchange__button,
          body.second-color .param,
          body.second-color .hud-bottom__wanted,
          body.second-color .speed-wrapper,
          body.second-color .ts-speedometer,
          body.second-color #app .report__content,
          body.second-color #app .report-right,
          body.second-color #app .report-button,
          body.second-color #app .report-appeal__item,
          body.second-color #app .info-card,
          body.second-color #app .info-card__data,
          body.second-color #app .admin-panel,
          body.second-color #app .admin-bottom__data .data-name .id,
          body.second-color #app .capture-table,
          body.second-color #app .capture-table__col-kills,
          body.second-color #app .capture-table__timer,
          body.second-color #app .radmir-chat-input__input,
          body.second-color #app .radmir-chat-hints__item,
          body.second-color #app .inventory-main,
          body.second-color #app .inventory-extra__container,
          body.second-color #app .player-interaction__container,
          body.second-color #app .player-interaction-favorite,
          body.second-color #app .player-interaction-layer {
            background: #0007 !important;
            border: .1vh solid #fff3;
          }

          body.second-color .hud-top .time-date .icon {
            background: url(${v}) center / 1.6vh no-repeat, #0009 !important
          }

          body.second-color .hud-top .server-online .icon {
            background: url(${A}) center / 1.6vh no-repeat, #0009 !important
          }

          body.second-color .hud-top .weapon-name .icon {
            background: url(${u}) center / 2vh no-repeat, #0009 !important
          }

          body.second-color .hud-top .weapon-ammo .icon {
            background: url(${y}) center / 1.6vh no-repeat, #0009 !important
          }

          body.second-color #app .hud-radmir-radar {
            border: .6vh solid #0007;
          }

          body.third-color .twenty-six .icon,
          body.third-color .bonus,
          body.third-color .server-value,
          body.third-color #app .login-auth,
          body.third-color #app .authorization-field__box,
          body.third-color #app .registration-form,
          body.third-color #app .registration-personalization,
          body.third-color #app .registration-bonuses,
          body.third-color #app .login-form,
          body.third-color #app .window-table__item,
          body.third-color #app .modal-container-wrapper,
          body.third-color #app .window .input-field,
          body.third-color #app .inventory-main,
          body.third-color #app .inventory-extra__container,
          body.third-color #app .inventory-container__box,
          body.third-color #app .inventory-action__modal,
          body.third-color #app .inventory-player__id,
          body.third-color .inventory-container__info__container,
          body.third-color #app .trade__card,
          body.third-color #app .trade__attention,
          body.third-color #app .trade__button,
          body.third-color #app .trade-items__container,
          body.third-color #app .manage-row,
          body.third-color #app .manage-card,
          body.third-color #app .manage__banner,
          body.third-color #app .manage-item,
          body.third-color #app .manage__container,
          body.third-color #app .stall__goods,
          body.third-color #app .stall__head,
          body.third-color #app .stall__goods-list__col,
          body.third-color #app .stall__good-data .data .price,
          body.third-color #app .auction--container,
          body.third-color #app .auction-lots__card,
          body.third-color #app .auction-modal,
          body.third-color #app .auction-button,
          body.third-color #app .tab-button,
          body.third-color #app .dice-queries,
          body.third-color #app .dice-modal,
          body.third-color #app .dice-game,
          body.third-color #app .dice-game__player-card,
          body.third-color #app .casino-exchange__container,
          body.third-color #app .casino-exchange__items,
          body.third-color #app .casino-exchange__tab,
          body.third-color #app .casino-exchange__button,
          body.third-color .param,
          body.third-color .safe-zone,
          body.third-color .hud-bottom__wanted,
          body.third-color .speed-wrapper,
          body.third-color .ts-speedometer,
          body.third-color #app .report__content,
          body.third-color #app .report-right,
          body.third-color #app .report-button,
          body.third-color #app .report-appeal__item,
          body.third-color #app .info-card,
          body.third-color #app .info-card__data,
          body.third-color #app .admin-panel,
          body.third-color #app .admin-bottom__data .data-name .id,
          body.third-color #app .capture-table,
          body.third-color #app .capture-table__col-kills,
          body.third-color #app .capture-table__timer,
          body.third-color #app .radmir-chat-input__input,
          body.third-color #app .radmir-chat-hints__item,
          body.third-color #app .inventory-main,
          body.third-color #app .inventory-extra__container,
          body.third-color #app .player-interaction__container,
          body.third-color #app .player-interaction-favorite,
          body.third-color #app .player-interaction-layer {
            background: #8da4bc55 !important;
            border: .1vh solid #fff3;
          }

          body.third-color .hud-top .time-date .icon {
            background: url(${v}) center / 1.6vh no-repeat, #8da4bc55 !important
          }

          body.third-color .hud-top .server-online .icon {
            background: url(${A}) center / 1.6vh no-repeat, #8da4bc55 !important
          }

          body.third-color .hud-top .weapon-name .icon {
            background: url(${u}) center / 2vh no-repeat, #8da4bc55 !important
          }

          body.third-color .hud-top .weapon-ammo .icon {
            background: url(${y}) center / 1.6vh no-repeat, #8da4bc55 !important
          }

          body.third-color #app .hud-radmir-radar {
            border: .6vh solid #8da4bc55;
          }

          #app .stall .case__info,
          #app .stall .units-time__title,
          #app .stall .units-time__unit,
          #app .stall .faction-visible__title,
          #app .stall .units-time__unit-sign {
            color: #fff !important;
            font-family: 'SF Pro';
          }

          #app .stall__good-data .data .timer,
          #app .stall__good-data .data .faction-visible_hidden {
            background: #4545451a;
          }

          #app .stall__good-data .data .faction-visible__icon {
            filter: brightness(0) saturate(100%) invert(100%);
            -webkit-filter: brightness(0) saturate(100%) invert(100%);
          }

          #app .stall__good-data .data .timer,
          #app .stall__good-data .data .faction-visible_hidden {
            background: #ffffff0d;
          }
          `,
          ""
        ]);

        n.exports = b.toString();
      },

      281(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTkgOGMwLTMgMS41MDAtNSAzLTYgMS41MDAgMSAzIDMgMyA2djEwSDl6TTkgMjBoNnYySDl6Ii8+PC9zdmc+";
      },

      309(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PGNpcmNsZSBjeD0iOSIgY3k9IjgiIHI9IjQiLz48cGF0aCBkPSJNMiAyMWMwLTQgMy02IDctNnM3IDIgNyA2TTE2IDQuNTAwYTQgNCAwIDAgMSAwIDdNMTggMTUuNTAwYzIuNTAwLjcwMCA0IDIuNTAwIDQgNS41MDAiLz48L3N2Zz4=";
      },

      314(n) {
        n.exports = function (n) {
          var e = [];
          return (
            (e.toString = function () {
              return this.map(function (e) {
                var o = "",
                  a = void 0 !== e[5];
                return (
                  e[4] && (o += "@supports (".concat(e[4], ") {")),
                  e[2] && (o += "@media ".concat(e[2], " {")),
                  a &&
                    (o += "@layer".concat(
                      e[5].length > 0 ? " ".concat(e[5]) : "",
                      " {"
                    )),
                  (o += n(e)),
                  a && (o += "}"),
                  e[2] && (o += "}"),
                  e[4] && (o += "}"),
                  o
                );
              }).join("");
            }),
            (e.i = function (n, o, a, t, r) {
              "string" == typeof n && (n = [[null, n, void 0]]);
              var i = {};
              if (a)
                for (var d = 0; d < this.length; d++) {
                  var p = this[d][0];
                  null != p && (i[p] = !0);
                }
              for (var s = 0; s < n.length; s++) {
                var l = [].concat(n[s]);
                (a && i[l[0]]) ||
                  (void 0 !== r &&
                    (void 0 === l[5] ||
                      (l[1] = "@layer".concat(
                        l[5].length > 0 ? " ".concat(l[5]) : "",
                        " {"
                      ).concat(l[1], "}")),
                    (l[5] = r)),
                  o &&
                    (l[2]
                      ? ((l[1] = "@media ".concat(l[2], " {").concat(l[1], "}")),
                        (l[2] = o))
                      : (l[2] = o)),
                  t &&
                    (l[4]
                      ? ((l[1] = "@supports ("
                          .concat(l[4], ") {")
                          .concat(l[1], "}")),
                        (l[4] = t))
                      : (l[4] = "".concat(t))),
                  e.push(l));
              }
            }),
            e
          );
        };
      },

      385(n) {
        n.exports = function (n, e) {
          return (
            e || (e = {}),
            n
              ? ((n = String(n.__esModule ? n.default : n)),
                e.hash && (n += e.hash),
                e.maybeNeedQuotes && /[\t\n\f\r "'=<>`]/.test(n)
                  ? '"'.concat(n, '"')
                  : n)
              : n
          );
        };
      },

      417(n) {
        n.exports = function (n, e) {
          return (
            e || (e = {}),
            n
              ? ((n = String(n.__esModule ? n.default : n)),
                /^['"].*['"]$/.test(n) && (n = n.slice(1, -1)),
                e.hash && (n += e.hash),
                /["'() \t\n]|(%20)/.test(n) || e.needQuotes
                  ? '"'.concat(n.replace(/"/g, '\\"').replace(/\n/g, "\\n"), '"')
                  : n)
              : n
          );
        };
      },

      426(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTEyIDJsMyA2LjUwMCA3IC44MDAtNS4yMDAgNC44MDAgMS40MDAgN0wxMiAxNy42MDAgNS44MDAgMjEuMTAwbDEuNDAwLTdMMiA5LjMwMGw3LS44MDB6Ii8+PC9zdmc+";
      },

      430(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PHBhdGggZD0iTTEyIDJsOCAzdjZjMCA1LTMuNTAwIDktOCAxMS00LjUwMC0yLTgtNi04LTExVjV6TTguNTAwIDEybDIuNTAwIDIuNTAwIDQuNTAwLTUiLz48L3N2Zz4=";
      },

      446(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iOSIvPjxwYXRoIGQ9Ik0xMiA3djVsMyAyIi8+PC9zdmc+";
      },

      601(n) {
        n.exports = function (n) {
          return n[1];
        };
      },

      615(n, e, o) {
        var a = o(385),
          t = o(879),
          r = o(128),
          i = o(430),
          d = o(796),
          p = o(874),
          s = o(671),
          l = o(426),
          c = a(t),
          h = a(r),
          f = a(i),
          b = a(d),
          g = a(p),
          v = a(s),
          A = a(l),
          u = `
          <div class="twenty-six">
            <div class="hud-top">
              <div class="server">
                <div class="bonus">X3</div>
                <div class="server-text">Radmir <span>RP</span></div>
                <div class="server-value">02</div>
              </div>
              <div class="main-data">
                <div class="item time-date">
                  <div class="icon"></div>
                  <div class="time">22:05</div>
                  <div class="date">04/05</div>
                </div>
                <div class="item server-online">
                  <div class="icon"></div>
                  <div class="value">725</div>
                </div>
                <div class="item player-id">
                  <div class="icon">ID</div>
                  <div class="value">205</div>
                </div>
                <div class="weapon">
                  <div class="item weapon-ammo">
                    <div class="icon"></div>
                    <div class="value">
                      <div class="ammoInClip">50</div>
                      <div class="totalAmmo">/200</div>
                    </div>
                  </div>
                  <div class="item weapon-name">
                    <div class="icon"></div>
                    <div class="value">Desert Eagle</div>
                  </div>
                </div>
              </div>
              <div class="money">
                <div class="value">$ 100.046.749</div>
                <div class="icon">$</div>
              </div>
            </div>
            <div class="hud-bottom">
              <div class="advanced-params">
                <div class="freeze param">
                  <img src="${c}" class="param-icon">
                  <div class="param-value">100</div>
                </div>
                <div class="breath param">
                  <img src="${h}" class="param-icon">
                  <div class="param-value">100</div>
                </div>
              </div>
              <div class="safe-zone">
                <img src="${f}" class="zone-icon">
                <div class="zone-text">Безопасная зона</div>
              </div>
              <div class="hud-bottom__wrapper">
                <div class="radar"></div>
                <div class="hud-bottom__data">
                  <div class="hud-bottom__params">
                    <div class="health param">
                      <img src="${b}" class="param-icon">
                      <div class="param-value">100</div>
                    </div>
                    <div class="armour param">
                      <img src="${g}" class="param-icon">
                      <div class="param-value">100</div>
                    </div>
                    <div class="hunger param">
                      <img src="${v}" class="param-icon">
                      <div class="param-value">100</div>
                    </div>
                  </div>
                  <div class="hud-bottom__wanted">
                    <div class="wanted-row">
                      <img src="${A}" class="star wanted-active">
                      <img src="${A}" class="star wanted-active">
                      <img src="${A}" class="star wanted-active">
                      <img src="${A}" class="star wanted-inactive">
                      <img src="${A}" class="star wanted-inactive">
                      <img src="${A}" class="star wanted-inactive">
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        `;

        n.exports = u;
      },

      652(n) {
        n.exports = "";
      },

      670(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTIgN2gyMHY1aC04bC0xIDNoLTNsLTEuNTAwIDZINGwyLTlIMnoiLz48L3N2Zz4=";
      },

      671(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTYgMnY3YTIuNTAwIDIuNTAwIDAgMCAwIDIgMi40NTBWMjJoMlYxMS40NTBBMi41MDAgMi41MDAgMCAwIDAgMTIgOVYyaC0xLjUwMHY2aC0xVjJoLTF2NmgtMVYyek0xOCAyYy0yLjUwMCAxLTQgNC00IDh2NGgydjhoMnoiLz48L3N2Zz4=";
      },

      679(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTE1IDRMNyAxMmw4IDh6Ii8+PC9zdmc+";
      },

      796(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTEyIDIxUzMgMTUuNSAzIDlhNC44IDQuOCAwIDAgMSA5LTIuNEE0LjggNC44IDAgMCAxIDIxIDljMCA2LjUwMC05IDEyLTkgMTJ6Ii8+PC9zdmc+";
      },

      827(n, e, o) {
        var a = o(385)(o(679)),
          t = `
          <div class="ts-speedometer">
            <div class="speed-value">
              <div class="value">100</div>
              <div class="label">km/h</div>
            </div>
            <div class="speed-wrapper">
              <div class="speed-wrapper-row">
                <div class="turns">
                  <div class="turn"><img src="${a}"></div>
                  <div class="turn"><img src="${a}"></div>
                </div>
                <div class="indicators">
                  <div class="engine">
                    <svg width="1.3vh" height="1.3vh" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 9h3l2-3h6v3h3l3 2v6h-3l-2 2H8l-4-4z"/></svg>
                  </div>
                  <div class="lights">
                    <svg width="1.3vh" height="1.3vh" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M13 5c5 0 8 3 8 7s-3 7-8 7zM3 7h6M3 12h6M3 17h6"/></svg>
                  </div>
                  <div class="doors">
                    <svg width="1.3vh" height="1.3vh" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 11V7a6 6 0 0 1 12 0v4M5 11h14v10H5z"/></svg>
                  </div>
                  <div class="rem">
                    <svg width="1.3vh" height="1.3vh" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3v18M6 8l12 8M18 8L6 16"/></svg>
                  </div>
                </div>
              </div>
              <div class="speed-wrapper-row">
                <div class="speed-data">
                  <div class="speed-fuel">
                    <div class="fuel-icon">
                      <svg width="1.3vh" height="1.3vh" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 21V4h10v17M3 21h12M14 9h3l2 2v7a1.500 1.500 0 0 0 3 0V8l-3-3"/></svg>
                    </div>
                    <div class="fuel-value"><span>63</span>L</div>
                  </div>
                  <div class="speed-wash danger">
                    <div class="wash-icon">
                      <svg width="1.3vh" height="1.3vh" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3s7 7 7 12a7 7 0 0 1-14 0c0-5 7-12 7-12z"/></svg>
                    </div>
                    <div class="wash-value"><span>99</span>%</div>
                  </div>
                </div>
                <div class="speed-mileage"><span>000924</span>km</div>
              </div>
            </div>
          </div>
        `;

        n.exports = t;
      },

      874(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI+PHBhdGggZD0iTTEyIDJsOCAzdjZjMCA1LTMuNTAwIDktOCAxMS00LjUwMC0yLTgtNi04LTExVjV6Ii8+PC9zdmc+";
      },

      879(n) {
        n.exports = "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PHBhdGggZD0iTTEyIDJ2MjBNMy4zMDAgN2wxNy40MDAgMTBNMy4zMDAgMTdMMjAuNzAwIDciLz48L3N2Zz4=";
      },

      887(n) {
        n.exports = "";
      }
    };

    var e = {};

    function o(a) {
      var t = e[a];
      if (void 0 !== t) return t.exports;
      var r = (e[a] = { id: a, exports: {} });
      return n[a](r, r.exports, o), r.exports;
    }

    o.n = (n) => {
      var e = n && n.__esModule ? () => n.default : () => n;
      return o.d(e, { a: e }), e;
    };

    o.d = (n, e) => {
      for (var a in e)
        o.o(e, a) &&
          !o.o(n, a) &&
          Object.defineProperty(n, a, { enumerable: !0, get: e[a] });
    };

    o.o = (n, e) => Object.prototype.hasOwnProperty.call(n, e);

    var a = o(615),
      t = o.n(a),
      d = o(827),
      p = o.n(d),
      s = o(145),
      l = o.n(s);

    window.scriptName = "NELACOSTE AURORA";

    const c = {
      hud: {
        hudEl: null,
        hud_topEl: null,
        hud_bottomEl: null,
        moneyEl: null,
        greenZoneEl: null,
        microphone: null,
        time: null,
        date: null,
        playerId: null,
        serverOnline: null,
        healthEl: { wrapper: null, value: null },
        armourEl: { wrapper: null, value: null },
        hungerEl: { wrapper: null, value: null },
        breathEl: { wrapper: null, value: null },
        freezeEl: { wrapper: null, value: null },
        wanted: { wrapper: null, els: [] },
        weaponEl: {
          wrapper: null,
          ammoEl: { wrapper: null, ammoInClip: null, totalAmmo: null },
          nameEl: null
        },
        server: { wrapper: null, value: null },
        bonusEl: null,

        setupHud(n) {
          this.hudEl = n;
          this.hud_topEl = n.querySelector(".hud-top");
          this.hud_bottomEl = n.querySelector(".hud-bottom");
          this.server.wrapper = n.querySelector(".server");
          this.server.value = n.querySelector(".server-value");
          this.bonusEl = n.querySelector(".bonus");
          this.wanted.wrapper = n.querySelector(".hud-bottom__wanted");
          this.wanted.els = n.querySelector(".wanted-row").children;
          this.moneyEl = n.querySelector(".money .value");
          this.weaponEl.wrapper = n.querySelector(".weapon");
          this.weaponEl.ammoEl.wrapper = n.querySelector(".weapon-ammo");
          this.weaponEl.ammoEl.ammoInClip = n.querySelector(".ammoInClip");
          this.weaponEl.ammoEl.totalAmmo = n.querySelector(".totalAmmo");
          this.weaponEl.nameEl = n.querySelector(".weapon-name .value");
          this.healthEl.wrapper = n.querySelector(".health.param");
          this.healthEl.value = n.querySelector(".health.param .param-value");
          this.hungerEl.wrapper = n.querySelector(".hunger.param");
          this.hungerEl.value = n.querySelector(".hunger.param .param-value");
          this.armourEl.wrapper = n.querySelector(".armour.param");
          this.armourEl.value = n.querySelector(".armour.param .param-value");
          this.freezeEl.wrapper = n.querySelector(".freeze.param");
          this.freezeEl.value = n.querySelector(".freeze.param .param-value");
          this.breathEl.wrapper = n.querySelector(".breath.param");
          this.breathEl.value = n.querySelector(".breath.param .param-value");
          this.greenZoneEl = n.querySelector(".safe-zone");
          this.time = n.querySelector(".time");
          this.date = n.querySelector(".date");
          this.playerId = n.querySelector(".player-id .value");
          this.serverOnline = n.querySelector(".server-online .value");
        },

        formatMoney: (n) =>
          n.toString().replace(/\B(?=(\d{3})+(?!\d))/g, "."),

        onInfoChange(n, e) {
          if (
            ("show" != n && "showBars" !== n) ||
            (this.hudEl.style.display = +e >= 1 ? "" : "none"),
            "ammoInClip" == n &&
              (this.weaponEl.ammoEl.ammoInClip.innerHTML = e),
            "totalAmmo" == n &&
              (this.weaponEl.ammoEl.totalAmmo.innerHTML = `/${e}`),
            "setHelloween" === n && (window.interface("Hud").isHellowen = !1),
            "setEaster" === n && (window.interface("Hud").isEaster = !1),
            "setNewYear" === n && (window.interface("Hud").isNewYear = !1),
            "health" == n &&
              ((this.healthEl.value.innerHTML = e),
              this.healthEl.wrapper.classList.toggle("danger", e <= 25)),
            "hunger" == n &&
              ((this.hungerEl.value.innerHTML = e),
              this.hungerEl.wrapper.classList.toggle("danger", e <= 25)),
            "armour" == n &&
              ((this.armourEl.value.innerHTML = e),
              this.armourEl.wrapper.classList.toggle("danger", e <= 25),
              (this.armourEl.wrapper.style.display = e > 0 ? "flex" : "none")),
            "freeze" == n &&
              ((this.freezeEl.value.innerHTML = e),
              this.freezeEl.wrapper.classList.toggle("danger", e <= 25)),
            "setServer" == n
          ) {
            const n = e,
              o = "0".repeat(2 - n.toString().length);
            (this.server.value.innerHTML = `${o}${n}`),
              (this.server.wrapper.style.display = e > 0 ? "flex" : "none");
          }

          if (
            ("setBonus" == n &&
              ((this.bonusEl.innerHTML = `X${e}`),
              (this.bonusEl.style.display = e > 1 ? "flex" : "none")),
            "wanted" == n)
          ) {
            0 === e
              ? (this.wanted.wrapper.classList.remove("is-active"),
                setTimeout(() => (this.wanted.wrapper.style.display = "none"), 350))
              : (this.wanted.wrapper.style.display = "flex",
                setTimeout(() => this.wanted.wrapper.classList.add("is-active"), 350));

            for (let n = 0; n < 6; n += 1)
              this.wanted.els[n].className =
                (5 - n) / e >= 1 || (5 - n == 0 && 0 == e)
                  ? "star wanted-inactive"
                  : "star wanted-active";
          }

          "money" == n && (this.moneyEl.innerHTML = `$ ${this.formatMoney(e)}`),
            "weapon" == n &&
              ((this.weaponEl.wrapper.style.display = 0 === e ? "none" : "flex"),
              (this.weaponEl.ammoEl.wrapper.style.display = e >= 16 ? "flex" : "none"),
              (this.weaponEl.nameEl.innerHTML =
                1 == e ? "Кастет" :
                2 == e ? "Коса" :
                3 == e ? "Полиц. дубинка" :
                4 == e ? "Нож" :
                5 == e ? "Бита" :
                6 == e ? "Лопата" :
                7 == e ? "Кий" :
                8 == e ? "Мачета" :
                9 == e ? "Бензопила" :
                (10 == e || 11 == e || 12 == e || 13 == e) ? "Дилдо (18+)" :
                14 == e ? "Цветы" :
                15 == e ? "Топор" :
                16 == e ? "Граната" :
                17 == e ? "Дымовая граната" :
                18 == e ? "Коктейль молотова" :
                22 == e ? "Пистолет Макарова" :
                23 == e ? "Пистолет с глушаком" :
                24 == e ? "Дигл" :
                25 == e ? "Дробовик" :
                26 == e ? "Обрез" :
                27 == e ? "Такт. дробовик" :
                28 == e ? "Микро-узи" :
                29 == e ? "MP5" :
                30 == e ? "AK-47" :
                31 == e ? "M4" :
                32 == e ? "Тес-9" :
                33 == e ? "Винтовка" :
                34 == e ? "СВД" :
                35 == e ? "РПГ" :
                36 == e ? "Базука" :
                37 == e ? "Огнемёт" :
                38 == e ? "Миниган" :
                39 == e ? "С4" :
                40 == e ? "Кнопка детонатора" :
                41 == e ? "Баллончик" :
                42 == e ? "Огнетушитель" :
                43 == e ? "Фотоаппарат" :
                46 == e ? "Парашют" : "")),
            "breath" == n &&
              ((this.breathEl.wrapper.style.display = e < 99 ? "flex" : "none"),
              (this.breathEl.value.innerHTML = e)),
            "isShowFreeze" === n && e && (this.freezeEl.wrapper.style.display = "flex"),
            "isShowFreeze" !== n || e || (this.freezeEl.wrapper.style.display = "none"),
            "showGreenZoneTab" === n &&
              ((this.greenZoneEl.style.display = "flex"),
              setTimeout(() => this.greenZoneEl.classList.add("is-active"), 350)),
            "hideGreenZoneTab" === n &&
              (this.greenZoneEl.classList.remove("is-active"),
              setTimeout(() => (this.greenZoneEl.style.display = "none"), 350));
        },

        getMoscowHour(n) {
          const e = n.getTime() + 6e4 * n.getTimezoneOffset(),
            o = new Date(e + 108e5);
          return String(o.getHours()).padStart(2, "0");
        },

        startUpdateDate() {
          setInterval(() => {
            const n = new Date(),
              e =
                "computer" === c.gameTime.config.data.timezone
                  ? String(n.getHours()).padStart(2, "0")
                  : this.getMoscowHour(n),
              o = String(n.getMinutes()).padStart(2, "0"),
              a = String(n.getDate()).padStart(2, "0"),
              t = String(n.getMonth() + 1).padStart(2, "0");

            (this.time.innerHTML = `${e}:${o}`),
              (this.date.innerHTML = `${a}/${t}`);
          }, 1e3);
        },

        playerInfo() {
          function n(n) {
            (async function () {
              return new Promise((n, e) => {
                i.events.send("Game:SAMP:LocalPlayerID").callback((o) => {
                  o instanceof Error ? e(+o) : n(+o);
                });
              });
            })()
              .then((e) => (n.innerHTML = e))
              .catch((n) => console.error(n));
          }

          null !== this.playerId &&
            null !== this.serverOnline &&
            (n(this.playerId),
            i.openInterfaceOptions.addListenerToOpenInterface({
              callBack: () => n(this.playerId),
              notShow: !1,
              forInterface: "Authorization"
            }),
            setInterval(() => {
              requestAnimationFrame(() => {
                return (
                  (n = this.serverOnline),
                  void (async function () {
                    return new Promise((n, e) => {
                      i.events.send("Game:SAMP:ServerOnline").callback((o) => {
                        o instanceof Error ? e(+o) : n(+o);
                      });
                    });
                  })()
                    .then((e) => (n.innerHTML = e))
                    .catch((n) => console.error(n))
                );
                var n;
              });
            }, 100));
        },

        setStyles() {
          const n = document.createElement("style");
          n.innerHTML = l();
          document.head.appendChild(n);
        },

        setFontsStyles() {
          const n = document.createElement("style");
          n.innerHTML = `
            @font-face { font-family: "SF Pro"; font-style: normal; font-weight: 300; src: url("${r("SFPro/SF-Pro-Display-Light.otf")}") format("opentype"); }
            @font-face { font-family: "SF Pro"; font-style: italic; font-weight: 300; src: url("${r("SFPro/SF-Pro-Display-LightItalic.otf")}") format("opentype"); }
            @font-face { font-family: "SF Pro"; font-style: normal; font-weight: 400; src: url("${r("SFPro/SF-Pro-Display-Regular.otf")}") format("opentype"); }
            @font-face { font-family: "SF Pro"; font-style: italic; font-weight: 400; src: url("${r("SFPro/SF-Pro-Display-RegularItalic.otf")}") format("opentype"); }
            @font-face { font-family: "SF Pro"; font-style: normal; font-weight: 500; src: url("${r("SFPro/SF-Pro-Display-Medium.otf")}") format("opentype"); }
            @font-face { font-family: "SF Pro"; font-style: italic; font-weight: 500; src: url("${r("SFPro/SF-Pro-Display-MediumItalic.otf")}") format("opentype"); }
            @font-face { font-family: "SF Pro"; font-style: normal; font-weight: 600; src: url("${r("SFPro/SF-Pro-Display-Semibold.otf")}") format("opentype"); }
            @font-face { font-family: "SF Pro"; font-style: normal; font-weight: 700; src: url("${r("SFPro/SF-Pro-Display-Bold.otf")}") format("opentype"); }
            @font-face { font-family: "SF Pro"; font-style: italic; font-weight: 700; src: url("${r("SFPro/SF-Pro-Display-BoldItalic.otf")}") format("opentype"); }
            @font-face { font-family: "SF Rounded"; font-style: normal; font-weight: 300; src: url("${r("SFPro/SF-Pro-Rounded-Light.otf")}") format("opentype"); }
            @font-face { font-family: "SF Rounded"; font-style: normal; font-weight: 400; src: url("${r("SFPro/SF-Pro-Rounded-Regular.otf")}") format("opentype"); }
            @font-face { font-family: "SF Rounded"; font-style: normal; font-weight: 500; src: url("${r("SFPro/SF-Pro-Rounded-Medium.otf")}") format("opentype"); }
            @font-face { font-family: "SF Rounded"; font-style: normal; font-weight: 700; src: url("${r("SFPro/SF-Pro-Rounded-Bold.otf")}") format("opentype"); }
          `;
          document.head.appendChild(n);
        },

        init() {
          this.setStyles();
          this.setFontsStyles();
          this.startUpdateDate();
          i.utils.loadStyles(
            "https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&display=swap"
          );

          const n = i.addNewInterfaces.addNewHud(t(), "SEVER-hud", (n, e) =>
            this.onInfoChange(n, e)
          );

          this.setupHud(n);

          new MutationObserver((n) => {
            n.forEach((n) => {
              n.addedNodes.forEach((n) => {
                if ("IMG" === n.tagName && n.classList?.contains("player-interaction__sector")) {
                  const e = n.getAttribute("src");
                  if (!e) return;
                  e.startsWith("data:image") && n.remove();
                  e.includes("option_active.svg") && (n.src = "");
                }
              });
            });
          }).observe(document.body, { childList: !0, subtree: !0 });

          this.playerInfo();

          window.interface("Hud").setBonus(window.interface("Hud").bonus);
          window.interface("Hud").setServer(window.interface("Hud").server);
          window.interface("Hud").info.health = window.interface("Hud").info.health;
          window.interface("Hud").info.armour = window.interface("Hud").info.armour;
          window.interface("Hud").info.hunger = window.interface("Hud").info.hunger;
          window.interface("Hud").info.breath = window.interface("Hud").info.breath;
          window.interface("Hud").info.ammoInClip = window.interface("Hud").info.ammoInClip;
          window.interface("Hud").info.totalAmmo = window.interface("Hud").info.totalAmmo;
          window.interface("Hud").info.money = window.interface("Hud").info.money;
          window.interface("Hud").info.wanted = 0;
          window.interface("Hud").info.weapon = window.interface("Hud").info.weapon;
          window.interface("Hud").info.show = 0;
          window.interface("Hud").info.isShowFreeze = window.interface("Hud").info.isShowFreeze;
          window.interface("Hud").hideGreenZoneTab();

          i.game.chat.sendInput("/hudscalefix");
          i.notification.show(window.scriptName, "success", 2500);
        }
      },

      speedometer: {
        data: {
          $speedometer: null,
          $speedBar: null,
          $fuelBar: null,
          fuel: { $wrapper: null, $value: null },
          wash: { $wrapper: null, $value: null },
          mileage: { $value: null, $zeroes: null },
          speed: { $value: null, $zeroes: null },
          $turns: [],
          $lights: null,
          $rem: null,
          $engine: null,
          $key: null,
          $ticketsValue: null,
          turnInterval: -1
        },

        onChangeInfo(n, e) {
          try {
            "show" === n && 1 == +e && (this.data.$speedometer.style.opacity = "1"),
              "show" === n && 0 == +e && (this.data.$speedometer.style.opacity = "0"),
              "speed" === n && this.setSpeed(e),
              "mileage" === n && this.setMileage(e),
              "fuel" === n && this.setFuel(e),
              "wash" === n && (isNaN(100 * e) && (e = 0), this.setWash(+e)),
              "left" == n && this.data.$turns[0].classList.toggle("active", +e),
              "right" == n && this.data.$turns[1].classList.toggle("active", +e),
              "rem" == n && this.data.$rem.classList.toggle("active", e),
              "doors" == n && this.data.$key.classList.toggle("active", e),
              "temperature" == n && this.data.$engine.classList.toggle("active", e),
              "lights" == n && this.data.$lights.classList.toggle("active", e);
          } catch (n) {}
        },

        setWash(n) {
          this.data.wash.$wrapper.classList.toggle("danger", n >= 0.75),
            (this.data.wash.$value.innerHTML = Math.floor(100 * n));
        },

        setSpeed(n) {
          this.data.speed.$value.innerHTML = n;
        },

        setMileage(n) {
          this.data.mileage.$value.innerHTML = n.padStart(6, "0");
        },

        setFuel(n) {
          this.data.fuel.$wrapper.classList.toggle("danger", n <= 15);
          n > window.interface("Hud").speedometer.maxFuel &&
            (n = window.interface("Hud").speedometer.maxFuel);
          this.data.fuel.$value.innerHTML = n;
        },

        create() {
          this.data.mileage.$value = this.data.$speedometer.querySelector(".speed-mileage span");
          this.data.wash.$wrapper = this.data.$speedometer.querySelector(".speed-wash");
          this.data.wash.$value = this.data.$speedometer.querySelector(".wash-value span");
          this.data.fuel.$wrapper = this.data.$speedometer.querySelector(".speed-fuel");
          this.data.fuel.$value = this.data.$speedometer.querySelector(".fuel-value span");
          this.data.speed.$value = this.data.$speedometer.querySelector(".speed-value .value");
          this.data.$rem = this.data.$speedometer.querySelector(".rem");
          this.data.$lights = this.data.$speedometer.querySelector(".lights");
          this.data.$key = this.data.$speedometer.querySelector(".doors");
          this.data.$engine = this.data.$speedometer.querySelector(".engine");
          this.data.$turns = this.data.$speedometer.querySelector(".turns").children;
        },

        init() {
          this.onChangeInfo = this.onChangeInfo.bind(this);
          this.data.$speedometer = i.addNewInterfaces.addNewSpeedometer(
            p(),
            "SEVER-speedometer",
            this.onChangeInfo
          );
          this.data.$speedometer.style.opacity = "0";
          this.create();
          document.querySelector(".mods-loader-hud_container").appendChild(this.data.$speedometer);
        }
      },

      gameTime: {
        config: {
          path: "GameTime.json",
          data: { timezone: "computer" },
          save() {
            i.events.send("File:Write", {
              path: this.path,
              content: JSON.stringify(this.data)
            });
          },
          async load() {
            return new Promise((n) => {
              i.events.connection
                ? i.events.send("File:Read", { path: this.path }).callback((e) => {
                    if (e)
                      try {
                        const n = JSON.parse(e);
                        this.data = n;
                      } catch (n) {
                        i.logger.createLog("GameTime", `(error) [config] Parse failed: ${n}`);
                      }
                    else i.logger.createLog("GameTime", "(info) [config] Not found or empty");
                    n();
                  })
                : n();
            });
          }
        },
        init() {
          i.game.chat.registerCommand("/gametime", () =>
            i.game.interface.createDialog(
              2,
              "Game Time",
              "Текущий часовой пояс: " +
                ("server" === this.config.data.timezone ? "Сервер" : "Компьютер"),
              "Выбрать",
              "Назад",
              "Сервер<n>Компьютер<n>",
              (n) => {
                this.config.data.timezone = "Сервер" === n ? "server" : "computer";
                this.config.save();
              }
            )
          );
          this.config.load();
        }
      },

      changeHudColor: {
        data: {
          isMenuColors: !0,
          defaultColor: "first-color",
          color: "",
          prevColor: "",
          menuColors: [
            { id: "first-color", name: "White color" },
            { id: "second-color", name: "Black color" },
            { id: "third-color", name: "Sierra Blue color" }
          ]
        },

        loadConfig() {
          i.events.connection
            ? i.events.send("File:Read", { path: "color.cfg" }).callback((n) => {
                if (!n || n instanceof Error)
                  return (
                    (this.data.color = this.data.defaultColor),
                    void i.logger.createLog("ChangeHudColor", `Loaded color: ${this.data.color}`)
                  );
                this.data.color = n;
                i.logger.createLog("ChangeHudColor", `Loaded color: ${this.data.color}`);
              })
            : (this.data.color = this.data.defaultColor);
        },

        saveConfig(n) {
          i.events.connection &&
            i.events.send("File:Write", { path: "color.cfg", content: n });
        },

        changeColor(n) {
          this.data.prevColor && document.body.classList.remove(this.data.prevColor);
          document.body.classList.add(n);
          this.data.prevColor = n;
          n !== this.data.color &&
            ((this.data.color = n),
            this.saveConfig(n),
            c.hud.setFistSrc(n));
        },

        createMenu() {
          if (this.data.isMenuColors) {
            let n = "";
            for (let e of this.data.menuColors) n += e.name + "<n>";

            i.game.interface.createDialog(2, "Выбор цвета сборки", "", "Выбрать", "Закрыть", n, (n) => {
              const e = this.data.menuColors.find((e) => e.name === n);
              this.changeColor(e.id);
            });
          }
        },

        createEvents() {
          i.game.chat.registerCommand("/togglehudcolor", () => {
            this.data.isMenuColors = !this.data.isMenuColors;
            i.game.chat.addMessage(
              "{FFFFFF}Выбор цвета интерфейсов - {75bfff} " +
                (this.data.isMenuColors ? "Включен" : "Выключен"),
              "FFFFFF"
            );
          });

          i.game.chat.registerCommand("/hudcolor", () => this.createMenu());

          document.addEventListener("keydown", (n) => {
            !n.repeat && n.altKey && 88 === n.keyCode && this.createMenu();
          });
        },

        init() {
          setTimeout(() => {
            this.loadConfig();
            i.runtime.executeFunctionWhen(
              () => {
                this.changeColor(this.data.color);
                this.createEvents();
              },
              () => "" !== this.data.color,
              "change hud color"
            );
          }, 1e3);
        }
      },

      init() {
        /* старый HUD и спидометр отключены, вместо них AURORA HUD */
        this.gameTime.init();
        this.changeHudColor.init();

        i.openInterfaceOptions.setListenerToOpenInterface("Fuel", () => {
          setTimeout(() => {
            i.runtime.executeFunctionWhen(
              () => {
                window.interface("Fuel")._.components.FuelTank.methods.calcFill = function (n) {
                  let e = n.x - this.$refs.container.getBoundingClientRect().left;
                  if (n.touches) {
                    let o = n.touches[n.touches.length - 1];
                    const a = o.target.getBoundingClientRect().left;
                    o && (e = o.clientX - a);
                  }
                  const o = this.$el.offsetHeight,
                    a = Math.ceil((e / o) * 100);
                  return a > 100 ? 100 : a < 0 ? 0 : a;
                };
              },
              () => !1 !== window.interface("Fuel")
            );
          }, 100);
        });
      }
    };

    i.exchange.on("ModsLoader:Initialized", () => c.init());
  })();

  (() => {
    (function () {
      var n = "iPhone 18 Pro Max";
      var e = "ModsLoaderIphone18ProMax";

      var o = `
        body #app .phone {
          --phone-height: 64.6vh;
        }
        body #app .phone__body {
          box-sizing: border-box;
          width: 32.975vh;
          height: 67.295vh;
          padding: 1.4805vh 1.6825vh;
          border-radius: 0;
          background: none;
          box-shadow: none;
          transform: translate(calc(50vw - 16.015vh), 19.4vh) scale(0.85);
        }
        body #app .phone_preview .phone__body {
          transform: translate(calc(50vw - 16.015vh), 58.8vh) scale(0.85);
        }
        body #app .phone_preview-2 .phone__body {
          transform: translate(calc(50vw - 16.015vh), 53.8vh) scale(0.85);
        }
        body #app .phone_tablet .phone__body {
          width: 108.12vh;
          height: 62.9vh;
          padding: 1.2vh;
          border-radius: 3vh;
          background: #0b0b0d;
          transform: none;
        }
        body #app .phone__body::after {
          content: "";
          box-sizing: border-box;
          position: absolute;
          left: 0;
          top: 0;
          width: 32.975vh;
          height: 67.295vh;
          background: url("") 0 0 / 100% 100% no-repeat;
          z-index: 10;
          pointer-events: none;
        }
        body #app .phone_tablet .phone__body::after {
          width: 108.12vh;
          height: 62.9vh;
          border: 0.19vh solid #5d353c;
          border-radius: 3vh;
          background: none;
        }
        body #app .phone__body-border,
        body #app .phone__body-decor-button {
          display: none;
        }
        body #app .phone__screen-wrapper {
          box-sizing: border-box;
          flex-grow: 0;
          flex-shrink: 0;
          flex-basis: auto;
          width: 29.61vh;
          height: 64.334vh;
          margin: 0;
          border: none;
          border-radius: 4.2vh;
          background: #000;
          box-shadow: 0 0 0 0.2vh #000;
          z-index: 1;
        }
        body #app .phone_tablet .phone__screen-wrapper {
          width: 105.72vh;
          height: 60.5vh;
          border-radius: 1.9vh;
        }
        body #app .phone__screen {
          box-sizing: border-box;
          position: absolute;
          left: 0;
          top: 4.4vh;
          width: 29.61vh;
          height: 58.034vh;
          border-radius: 0;
        }
        body #app .phone_tablet .phone__screen {
          top: 3.6vh;
          width: 105.72vh;
          height: 55vh;
        }
        body #app .phone__header {
          box-sizing: border-box;
          position: absolute;
          left: 1.6825vh;
          top: 1.4805vh;
          width: 29.61vh;
          height: 4.38vh;
          padding: 0;
          z-index: 3;
        }
        body #app .phone_tablet .phone__header {
          left: 1.2vh;
          top: 1.2vh;
          width: 105.72vh;
          height: 3.6vh;
        }
        body #app .phone__header-info {
          box-sizing: border-box;
          left: 0;
          top: 0;
          right: 17.97vh;
          bottom: 0;
          width: 11.64vh;
          height: 4.38vh;
          padding: 0;
          justify-content: center;
        }
        body #app .phone_tablet .phone__header-info {
          right: 45.72vh;
          width: 60vh;
          height: 3.6vh;
          padding: 0 0 0 2.04vh;
          justify-content: flex-start;
        }
        body #app .phone_taxi-terminal .phone__header-info {
          padding: 0;
        }
        body #app .phone__date {
          margin: 0;
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          letter-spacing: 0.035vh;
          line-height: 1.62vh;
          text-transform: none;
        }
        body #app .phone__date span {
          display: none;
        }
        body #app .phone_tablet .phone__date span {
          display: flex;
          margin-left: 0.56vh;
          color: rgba(255, 255, 255, 0.6);
          font-weight: 600;
        }
        body #app .phone_tablet .phone__app-name {
          margin-left: 1.11vh;
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .phone__toggle-properties {
          box-sizing: border-box;
          position: absolute;
          left: 19.882vh;
          top: 1.08vh;
          width: 8.1vh;
          height: 2.22vh;
          margin: 0;
          border-radius: 1.11vh;
          background: url("") 50% 50% / 5.893vh 0.987vh no-repeat;
          cursor: pointer;
          transition: background-color 0.2s ease;
        }
        body #app .phone_tablet .phone__toggle-properties {
          left: 96.383vh;
          top: 0.69vh;
        }
        body #app .phone .phone__toggle-properties:hover {
          background-color: rgba(255, 255, 255, 0.18);
        }
        body #app .phone .phone__toggle-properties .phone-action-button__icon {
          display: none;
        }
        body #app .phone .phone__toggle-properties::before {
          content: "";
          position: absolute;
          left: 4.794vh;
          top: 0.617vh;
          width: 2.011vh;
          height: 0.987vh;
          border-radius: 0.317vh;
          background: #fff;
        }
        body #app .phone_taxi-terminal .phone__header {
          background: url("") 20.985vh 1.697vh / 5.893vh 0.987vh no-repeat;
        }
        body #app .phone_taxi-terminal .phone__header::after {
          content: "";
          position: absolute;
          left: 24.675vh;
          top: 1.697vh;
          width: 2.011vh;
          height: 0.987vh;
          border-radius: 0.317vh;
          background: #fff;
        }
        body #app .phone__header-buttons {
          box-sizing: border-box;
          position: absolute;
          left: 9.305vh;
          top: 62.634vh;
          width: 11vh;
          height: 1.7vh;
        }
        body #app .phone_tablet .phone__header-buttons {
          left: 46.36vh;
          top: 58.8vh;
          width: 13vh;
        }
        body #app .phone_preview .phone__header-buttons {
          top: 12.6vh;
        }
        body #app .phone .phone__close {
          box-sizing: border-box;
          position: relative;
          width: 11vh;
          height: 1.7vh;
          padding: 0;
          border-radius: 0;
          background: none;
          cursor: pointer;
        }
        body #app .phone_tablet .phone__close {
          width: 13vh;
        }
        body #app .phone .phone__close:hover {
          background: none;
        }
        body #app .phone .phone__close .phone-action-button__icon {
          display: none;
        }
        body #app .phone .phone__close::after {
          content: "";
          position: absolute;
          left: 0.825vh;
          top: 0.82vh;
          width: 9.35vh;
          height: 0.34vh;
          border-radius: 0.17vh;
          background: rgba(255, 255, 255, 0.9);
          box-shadow: 0 0 0.28vh rgba(0, 0, 0, 0.45);
        }
        body #app .phone_tablet .phone__close::after {
          left: 0.8vh;
          width: 11.4vh;
        }
        body #app .phone .phone__close:hover::after {
          background: #fff;
          box-shadow: 0 0 0.56vh rgba(255, 255, 255, 0.55);
        }
        body #app .phone .phone__close .phone-action-button__text {
          box-sizing: border-box;
          display: none;
          position: absolute;
          left: 1.5vh;
          top: -2.5vh;
          width: 8vh;
          height: 2.04vh;
          margin: 0;
          align-items: center;
          justify-content: center;
          border-radius: 1.02vh;
          background: rgba(28, 28, 30, 0.94);
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.11vh;
          font-weight: 500;
          line-height: 1.3vh;
        }
        body #app .phone_tablet .phone__close .phone-action-button__text {
          left: 2.5vh;
        }
        body #app .phone .phone__close:hover .phone-action-button__text {
          display: flex;
        }
        body #app .phone__properties {
          box-sizing: border-box;
          position: absolute;
          left: 2.5825vh;
          top: 5.9vh;
          width: 27.81vh;
          padding: 0;
          z-index: 4;
        }
        body #app .phone_tablet .phone__properties {
          left: 77.91vh;
          top: 5.4vh;
        }
        body #app .phone__property {
          box-sizing: border-box;
          width: 27.81vh;
          margin-bottom: 0.74vh;
          padding: 0.93vh 1.2vh;
          border: 0.09vh solid rgba(255, 255, 255, 0.14);
          border-radius: 1.67vh;
          background: rgba(38, 38, 42, 0.94);
          box-shadow: 0 0.74vh 2.22vh rgba(0, 0, 0, 0.35);
        }
        body #app .phone__property-title {
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.2vh;
          font-style: normal;
          font-weight: 600;
          text-transform: none;
        }
        body #app .phone__properties .phone-range .container {
          border-radius: 0.74vh;
        }
        body #app .phone__properties .phone-range .container .left {
          border-radius: 0.74vh 0 0 0.74vh !important;
        }
        body #app .phone .fullscreen-call {
          border-radius: 4.2vh;
        }
        body #app .phone_tablet .fullscreen-call {
          border-radius: 1.9vh;
        }
        body #app .phone .call .call__modal {
          top: 4.4vh;
        }
        body #app .phone_tablet .call .call__modal {
          top: 3.6vh;
        }
        body #app .phone__notification {
          box-sizing: border-box;
          left: 1.6825vh;
          top: 6.2vh;
          right: 1.6825vh;
          width: 29.61vh;
        }
        body #app .phone_tablet .phone__notification {
          left: 1.2vh;
          top: 5.1vh;
          right: 1.2vh;
          width: 105.72vh;
        }
        body #app .phone__taxi-order-banner {
          box-sizing: border-box;
          left: 2.9825vh;
          top: 6.4vh;
          right: 2.9825vh;
          width: 27.01vh;
        }
        body #app .phone-main-screen-root {
          box-sizing: border-box;
          width: 29.61vh;
          height: 58.034vh;
        }
        body #app .phone-main-screen__wallpaper {
          left: 0;
          top: -4.4vh;
          right: 0;
          bottom: -1.9vh;
          width: 29.61vh;
          height: 64.334vh;
          border-radius: 4.2vh;
          background: url("") 50% 50% / cover no-repeat;
        }
        body #app .phone-main-screen,
        body #app .phone-main-screen .scrollable-container__container,
        body #app .phone-main-screen__apps,
        body #app .phone-main-screen__apps-container {
          box-sizing: border-box;
          position: absolute;
          left: 0;
          top: 0;
          width: 29.61vh;
          height: 59.934vh;
          margin: 0;
          padding: 0;
        }
        body #app .phone-main-screen__apps-container::before {
          content: "";
          box-sizing: border-box;
          position: absolute;
          left: 1.252vh;
          top: 51.137vh;
          width: 27.106vh;
          height: 7.587vh;
          border: 0.09vh solid rgba(255, 255, 255, 0.3);
          border-radius: 2.799vh;
          background: url("") 50% 50% / 100% 100% no-repeat; 
          box-shadow: 0 0.28vh 1.48vh rgba(0, 0, 0, 0.14);
        }
        body #app .phone-main-screen__apps-row {
          position: absolute;
          left: 0;
          top: 0;
          width: 0.09vh;
          height: 0.09vh;
          margin: 0;
          padding: 0;
          border: none;
          border-radius: 0;
          background: none;
        }
        body #app .iph18-icons {
          position: absolute;
          left: 0;
          top: 0;
          width: 0.09vh;
          height: 0.09vh;
        }
        body #app .phone-main-screen__app,
        body #app .iph18-icon {
          box-sizing: border-box;
          position: absolute;
          width: 4.714vh;
          height: 4.714vh;
          margin: 0;
          padding: 0;
          border-radius: 1.252vh;
          cursor: pointer;
        }
        body #app .phone-main-screen_hoverable .phone-main-screen__app:hover {
          transform: none;
        }
        body #app .phone-main-screen__app-img,
        body #app .iph18-icon__img {
          box-sizing: border-box;
          flex-shrink: 0;
          width: 4.714vh;
          height: 4.714vh;
          border-radius: 1.252vh;
          background-position: 50% 50%;
          background-repeat: no-repeat;
          background-size: 100% 100%;
        }
        body #app .phone-main-screen__app-shadow,
        body #app .iph18-icon__shade {
          box-sizing: border-box;
          position: absolute;
          left: 0;
          top: 0;
          right: 0;
          bottom: 0;
          width: 4.714vh;
          height: 4.714vh;
          border-radius: 1.252vh;
          background: rgba(0, 0, 0, 0.22);
        }
        body #app .iph18-icon__shade {
          opacity: 0;
          transition: opacity 0.25s ease;
        }
        body #app .iph18-icon:hover .iph18-icon__shade {
          opacity: 1;
        }
        body #app .phone-main-screen__app-label,
        body #app .iph18-icon__label {
          box-sizing: border-box;
          display: block;
          position: absolute;
          left: -0.884vh;
          top: 5.026vh;
          width: 6.482vh;
          height: 1.179vh;
          margin: 0;
          padding: 0;
          overflow: hidden;
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 0.884vh;
          font-style: normal;
          font-weight: 500;
          letter-spacing: 0.018vh;
          line-height: 1.179vh;
          text-align: center;
          text-overflow: ellipsis;
          text-shadow: 0 0 0.37vh rgba(0, 0, 0, 0.3);
          white-space: nowrap;
        }
        body .phone-main-screen__app-tooltip-wrapper {
          display: none;
        }
        body #app .iph18-game-calls .phone-main-screen__app-img {
          background-image: url("");
        }
        body #app .iph18-game-messages .phone-main-screen__app-img {
          background-image: url("");
        }
        body #app .iph18-game-camera .phone-main-screen__app-img {
          background-image: url("");
        }
        body #app .iph18-icon_calculator .iph18-icon__img {
          background-image: url("");
        }
        body #app .iph18-icon_site .iph18-icon__img {
          background-image: url("");
        }
        body #app .iph18-icon_forum .iph18-icon__img {
          background-image: url("");
        }
        body #app .iph18-icon_sborki .iph18-icon__img {
          background-image: url("");
        }
        body #app .iph18-icon_youtube .iph18-icon__img {
          background-image: url("");
        }
        body #app .iph18-icon_google .iph18-icon__img {
          background-image: url("");
        }
        body #app .iph18-icon_twitch .iph18-icon__img {
          background-image: url("");
        }
        body #app .iph18-icon_vk .iph18-icon__img {
          background-image: url("");
        }
        body #app .iph18-icon_dragy .iph18-icon__img {
          background-image: url("");
        }
        body #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(1) {
          left: 2.652vh;
          top: 52.61vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(1) .phone-main-screen__app-label {
          display: none;
        }
        body #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(2) {
          left: 9.183vh;
          top: 52.61vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(2) .phone-main-screen__app-label {
          display: none;
        }
        body #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(3) {
          left: 15.713vh;
          top: 52.61vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(3) .phone-main-screen__app-label {
          display: none;
        }
        body #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(4) {
          left: 22.244vh;
          top: 52.61vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(4) .phone-main-screen__app-label {
          display: none;
        }
        body.iph18-dock-1 #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(1) {
          left: 12.448vh;
        }
        body.iph18-dock-2 #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(1) {
          left: 9.183vh;
        }
        body.iph18-dock-2 #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(2) {
          left: 15.713vh;
        }
        body.iph18-dock-3 #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(1) {
          left: 5.917vh;
        }
        body.iph18-dock-3 #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(2) {
          left: 12.448vh;
        }
        body.iph18-dock-3 #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(3) {
          left: 18.979vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(5) {
          left: 2.21vh;
          top: 2.229vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(1) .phone-main-screen__app:nth-child(5) {
          top: 14.3vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(1) {
          left: 9.035vh;
          top: 2.229vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(1) {
          top: 14.3vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(2) {
          left: 15.861vh;
          top: 2.229vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(2) {
          top: 14.3vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(3) {
          left: 22.686vh;
          top: 2.229vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(3) {
          top: 14.3vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(4) {
          left: 2.21vh;
          top: 9.619vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(4) {
          top: 21.69vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(5) {
          left: 9.035vh;
          top: 9.619vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(2) .phone-main-screen__app:nth-child(5) {
          top: 21.69vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(1) {
          left: 15.861vh;
          top: 9.619vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(1) {
          top: 21.69vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(2) {
          left: 22.686vh;
          top: 9.619vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(2) {
          top: 21.69vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(3) {
          left: 2.21vh;
          top: 17.009vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(3) {
          top: 29.08vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(4) {
          left: 9.035vh;
          top: 17.009vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(4) {
          top: 29.08vh;
        }
        body #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(5) {
          left: 15.861vh;
          top: 17.009vh;
        }
        body.iph18-banner #app .phone-main-screen__apps-row:nth-child(3) .phone-main-screen__app:nth-child(5) {
          top: 29.08vh;
        }
        body #app .iph18-slot-0 { left: 2.21vh; top: 2.229vh; }
        body.iph18-banner #app .iph18-slot-0 { top: 14.3vh; }
        body #app .iph18-slot-1 { left: 9.035vh; top: 2.229vh; }
        body.iph18-banner #app .iph18-slot-1 { top: 14.3vh; }
        body #app .iph18-slot-2 { left: 15.861vh; top: 2.229vh; }
        body.iph18-banner #app .iph18-slot-2 { top: 14.3vh; }
        body #app .iph18-slot-3 { left: 22.686vh; top: 2.229vh; }
        body.iph18-banner #app .iph18-slot-3 { top: 14.3vh; }
        body #app .iph18-slot-4 { left: 2.21vh; top: 9.619vh; }
        body.iph18-banner #app .iph18-slot-4 { top: 21.69vh; }
        body #app .iph18-slot-5 { left: 9.035vh; top: 9.619vh; }
        body.iph18-banner #app .iph18-slot-5 { top: 21.69vh; }
        body #app .iph18-slot-6 { left: 15.861vh; top: 9.619vh; }
        body.iph18-banner #app .iph18-slot-6 { top: 21.69vh; }
        body #app .iph18-slot-7 { left: 22.686vh; top: 9.619vh; }
        body.iph18-banner #app .iph18-slot-7 { top: 21.69vh; }
        body #app .iph18-slot-8 { left: 2.21vh; top: 17.009vh; }
        body.iph18-banner #app .iph18-slot-8 { top: 29.08vh; }
        body #app .iph18-slot-9 { left: 9.035vh; top: 17.009vh; }
        body.iph18-banner #app .iph18-slot-9 { top: 29.08vh; }
        body #app .iph18-slot-10 { left: 15.861vh; top: 17.009vh; }
        body.iph18-banner #app .iph18-slot-10 { top: 29.08vh; }
        body #app .iph18-slot-11 { left: 22.686vh; top: 17.009vh; }
        body.iph18-banner #app .iph18-slot-11 { top: 29.08vh; }
        body #app .iph18-slot-12 { left: 2.21vh; top: 24.399vh; }
        body.iph18-banner #app .iph18-slot-12 { top: 36.47vh; }
        body #app .iph18-slot-13 { left: 9.035vh; top: 24.399vh; }
        body.iph18-banner #app .iph18-slot-13 { top: 36.47vh; }
        body #app .iph18-slot-14 { left: 15.861vh; top: 24.399vh; }
        body.iph18-banner #app .iph18-slot-14 { top: 36.47vh; }
        body #app .iph18-slot-15 { left: 22.686vh; top: 24.399vh; }
        body.iph18-banner #app .iph18-slot-15 { top: 36.47vh; }
        body #app .iph18-slot-16 { left: 2.21vh; top: 31.789vh; }
        body.iph18-banner #app .iph18-slot-16 { top: 43.86vh; }
        body #app .iph18-slot-17 { left: 9.035vh; top: 31.789vh; }
        body.iph18-banner #app .iph18-slot-17 { top: 43.86vh; }
        body #app .iph18-slot-18 { left: 15.861vh; top: 31.789vh; }
        body.iph18-banner #app .iph18-slot-18 { top: 43.86vh; }
        body #app .iph18-slot-19 { left: 22.686vh; top: 31.789vh; }
        body.iph18-banner #app .iph18-slot-19 { top: 43.86vh; }
        body #app .iph18-slot-20 { left: 2.21vh; top: 39.179vh; }
        body #app .iph18-slot-21 { left: 9.035vh; top: 39.179vh; }
        body #app .iph18-slot-22 { left: 15.861vh; top: 39.179vh; }
        body #app .iph18-slot-23 { left: 22.686vh; top: 39.179vh; }
        body #app .iph18-icon_hidden { display: none; }
        body #app .iph18-alert {
          box-sizing: border-box;
          display: flex;
          flex-direction: row;
          position: absolute;
          left: 0;
          top: 0;
          width: 29.61vh;
          height: 64.334vh;
          align-items: center;
          justify-content: center;
          border-radius: 4.2vh;
          background: rgba(0, 0, 0, 0.2);
          z-index: 30;
          animation: iph18-fade 0.2s ease both;
        }
        body #app .iph18-alert__box {
          box-sizing: border-box;
          display: flex;
          flex-direction: column;
          flex-shrink: 0;
          width: 22.097vh;
          padding: 1.031vh;
          border-radius: 2.504vh;
          background: #ebebeb;
          box-shadow: 0 0.737vh 2.946vh rgba(0, 0, 0, 0.2), inset 0 0 0 0.074vh rgba(255, 255, 255, 0.55);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
          animation: iph18-alert-in 0.32s cubic-bezier(0.2, 0.9, 0.3, 1.15) both;
        }
        body #app .iph18-alert__title {
          box-sizing: border-box;
          width: 20.035vh;
          padding: 0.589vh 0.589vh 0;
          color: #000;
          font-size: 1.252vh;
          font-weight: 600;
          line-height: 1.62vh;
          white-space: normal;
        }
        body #app .iph18-alert__text {
          box-sizing: border-box;
          width: 20.035vh;
          padding: 0.737vh 0.589vh 1.768vh;
          color: #000;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
          white-space: normal;
        }
        body #app .iph18-alert__buttons {
          box-sizing: border-box;
          display: flex;
          flex-direction: row;
          width: 20.035vh;
          height: 3.536vh;
        }
        body #app .iph18-alert__button {
          box-sizing: border-box;
          flex-shrink: 0;
          width: 9.723vh;
          height: 3.536vh;
          border-radius: 1.768vh;
          cursor: pointer;
          font-size: 1.252vh;
          font-weight: 600;
          line-height: 3.536vh;
          text-align: center;
          white-space: nowrap;
          transition: background-color 0.15s ease, transform 0.15s ease;
        }
        body #app .iph18-alert__button:active {
          transform: scale(0.96);
        }
        body #app .iph18-alert__button_cancel {
          background: rgba(120, 120, 128, 0.16);
          color: #000;
        }
        body #app .iph18-alert__button_cancel:hover {
          background: rgba(120, 120, 128, 0.28);
        }
        body #app .iph18-alert__button_confirm {
          margin-left: 0.589vh;
          background: #0088ff;
          color: #fff;
        }
        body #app .iph18-alert__button_confirm:hover {
          background: #0a78dc;
        }
        body #app .iph18-screen {
          box-sizing: border-box;
          position: absolute;
          left: 0;
          top: 0;
          width: 29.61vh;
          height: 64.334vh;
          border-radius: 4.2vh;
          background: #000;
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
          z-index: 20;
          animation: iph18-open 0.36s cubic-bezier(0.2, 0.85, 0.25, 1) both;
        }
        body #app .iph18-screen_closing {
          animation: iph18-close 0.26s cubic-bezier(0.4, 0, 0.7, 0.2) both;
          pointer-events: none;
        }
        body #app .iph18-screen__home {
          box-sizing: border-box;
          position: absolute;
          left: 9.305vh;
          top: 62.634vh;
          width: 11vh;
          height: 1.7vh;
          cursor: pointer;
        }
        body #app .iph18-screen__home::after {
          content: "";
          position: absolute;
          left: 0.825vh;
          top: 0.82vh;
          width: 9.35vh;
          height: 0.34vh;
          border-radius: 0.17vh;
          background: rgba(255, 255, 255, 0.9);
          box-shadow: 0 0 0.28vh rgba(0, 0, 0, 0.45);
        }
        body #app .iph18-screen__home:hover::after {
          background: #fff;
          box-shadow: 0 0 0.56vh rgba(255, 255, 255, 0.55);
        }
        body #app .iph18-screen__home-label {
          box-sizing: border-box;
          display: none;
          position: absolute;
          left: 1.5vh;
          top: -2.5vh;
          width: 8vh;
          height: 2.04vh;
          border-radius: 1.02vh;
          background: rgba(28, 28, 30, 0.94);
          color: #fff;
          font-size: 1.11vh;
          font-weight: 500;
          line-height: 2.04vh;
          text-align: center;
          white-space: nowrap;
        }
        body #app .iph18-screen__home:hover .iph18-screen__home-label {
          display: block;
        }
        body #app .iph18-calc__history {
          box-sizing: border-box;
          position: absolute;
          left: 1.105vh;
          top: 17.088vh;
          width: 27.4vh;
          height: 1.915vh;
          padding: 0 0.589vh;
          overflow: hidden;
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.473vh;
          font-weight: 400;
          line-height: 1.915vh;
          text-align: right;
          white-space: nowrap;
        }
        body #app .iph18-calc__value {
          box-sizing: border-box;
          position: absolute;
          left: 1.105vh;
          top: 19.298vh;
          width: 27.4vh;
          height: 6.334vh;
          padding: 0 0.589vh;
          overflow: hidden;
          color: #fff;
          font-size: 5.598vh;
          font-weight: 300;
          line-height: 6.718vh;
          text-align: right;
          white-space: nowrap;
        }
        body #app .iph18-calc__value_2 {
          padding-top: 1.412vh;
          font-size: 4.125vh;
          line-height: 4.95vh;
        }
        body #app .iph18-calc__value_3 {
          padding-top: 2.542vh;
          font-size: 2.946vh;
          line-height: 3.535vh;
        }
        body #app .iph18-calc__value_4 {
          padding-top: 3.318vh;
          font-size: 2.136vh;
          line-height: 2.563vh;
        }
        body #app .iph18-calc__key {
          box-sizing: border-box;
          display: flex;
          flex-direction: row;
          position: absolute;
          height: 6.187vh;
          align-items: center;
          justify-content: center;
          border-radius: 3.094vh;
          cursor: pointer;
          transition: background-color 0.12s ease;
        }
        body #app .iph18-calc__key-text {
          color: #fff;
          font-size: 2.504vh;
          font-weight: 400;
          line-height: 3.094vh;
          text-align: center;
        }
        body #app .iph18-calc__key_num {
          background: #333336;
        }
        body #app .iph18-calc__key_num:hover {
          background: #4a4a4e;
        }
        body #app .iph18-calc__key_fn {
          background: #5c5c61;
        }
        body #app .iph18-calc__key_fn:hover {
          background: #77777c;
        }
        body #app .iph18-calc__key_fn .iph18-calc__key-text {
          font-size: 2.062vh;
          font-weight: 500;
        }
        body #app .iph18-calc__key_op {
          background: #ff9f0a;
        }
        body #app .iph18-calc__key_op:hover {
          background: #ffb840;
        }
        body #app .iph18-calc__key_op .iph18-calc__key-text {
          font-size: 2.946vh;
        }
        body #app .iph18-calc__key_wide {
          justify-content: flex-start;
          padding-left: 2.43vh;
        }
        body #app .iph18-calc__key_erase .iph18-calc__key-text {
          width: 2.504vh;
          height: 1.915vh;
          background: url("") 50% 50% / 100% 100% no-repeat;
        }
        body #app .iph18-screen_dragy {
          background: #000;
        }
        body #app .iph18-dragy {
          position: absolute;
          left: 0;
          top: 0;
          width: 29.61vh;
          height: 64.334vh;
        }
        body #app .iph18-dragy__glow {
          position: absolute;
          left: 0;
          top: 0;
          width: 29.61vh;
          height: 64.334vh;
          border-radius: 4.2vh;
          background: radial-gradient(circle at 50% 32%, rgba(10, 132, 255, 0.3), rgba(10, 132, 255, 0) 30vh);
          transition: opacity 0.6s ease;
        }
        body #app .iph18-dragy_running .iph18-dragy__glow {
          animation: iph18-dragy-glow 1.6s ease-in-out infinite;
        }
        @keyframes iph18-dragy-glow {
          0% { opacity: 0.75; }
          50% { opacity: 1; }
          100% { opacity: 0.75; }
        }
        body #app .iph18-dragy__title {
          position: absolute;
          left: 1.179vh;
          top: 4.861vh;
          width: 14.731vh;
          height: 2.504vh;
          color: #fff;
          font-size: 2.062vh;
          font-weight: 700;
          letter-spacing: 0.028vh;
          line-height: 2.504vh;
          white-space: nowrap;
        }
        body #app .iph18-dragy__status {
          box-sizing: border-box;
          position: absolute;
          left: 16.646vh;
          top: 5.082vh;
          width: 11.785vh;
          height: 2.062vh;
          padding-left: 1.915vh;
          border-radius: 1.031vh;
          background: rgba(118, 118, 128, 0.24);
          color: #fff;
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.022vh;
          line-height: 2.062vh;
          white-space: nowrap;
        }
        body #app .iph18-dragy__status-dot {
          position: absolute;
          left: 0.81vh;
          top: 0.737vh;
          width: 0.589vh;
          height: 0.589vh;
          border-radius: 0.295vh;
          background: #8e8e93;
          transition: background-color 0.3s ease;
        }
        body #app .iph18-dragy_armed .iph18-dragy__status-dot {
          background: #ff9230;
          animation: iph18-dragy-blink 1s ease-in-out infinite;
        }
        body #app .iph18-dragy_running .iph18-dragy__status-dot {
          background: #30d158;
        }
        @keyframes iph18-dragy-blink {
          0% { opacity: 1; }
          50% { opacity: 0.25; }
          100% { opacity: 1; }
        }
        body #app .iph18-dragy__gauge {
          position: absolute;
          left: 3.756vh;
          top: 9.133vh;
          width: 22.097vh;
          height: 22.097vh;
        }
        body #app .iph18-dragy__gauge-svg {
          position: absolute;
          left: 0;
          top: 0;
          width: 22.097vh;
          height: 22.097vh;
        }
        body #app .iph18-dragy__arc {
          transition: stroke-dashoffset 0.25s linear;
        }
        body #app .iph18-dragy__speed {
          position: absolute;
          left: 0;
          top: 6.482vh;
          width: 22.097vh;
          height: 6.187vh;
          color: #fff;
          font-size: 5.893vh;
          font-weight: 700;
          letter-spacing: -0.074vh;
          line-height: 6.187vh;
          text-align: center;
          white-space: nowrap;
        }
        body #app .iph18-dragy__unit {
          position: absolute;
          left: 0;
          top: 12.669vh;
          width: 22.097vh;
          height: 1.473vh;
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
          letter-spacing: 0.015vh;
          line-height: 1.473vh;
          text-align: center;
        }
        body #app .iph18-dragy__timer {
          position: absolute;
          left: 6.629vh;
          top: 15.173vh;
          width: 8.839vh;
          height: 2.504vh;
          border-radius: 1.252vh;
          background: rgba(118, 118, 128, 0.24);
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
          letter-spacing: 0.029vh;
          line-height: 2.504vh;
          text-align: center;
          white-space: nowrap;
          transition: background-color 0.3s ease, color 0.3s ease;
        }
        body #app .iph18-dragy_running .iph18-dragy__timer {
          background: rgba(10, 132, 255, 0.28);
          color: #5ac8fa;
        }
        body #app .iph18-dragy__tick {
          position: absolute;
          top: 19.298vh;
          width: 2.946vh;
          height: 1.179vh;
          color: rgba(235, 235, 245, 0.3);
          font-size: 0.884vh;
          font-weight: 600;
          line-height: 1.179vh;
          text-align: center;
        }
        body #app .iph18-dragy__tick_min { left: 3.388vh; }
        body #app .iph18-dragy__tick_max { left: 15.763vh; }
        body #app .iph18-dragy__tile {
          box-sizing: border-box;
          position: absolute;
          top: 32.851vh;
          width: 8.397vh;
          height: 6.776vh;
          border-radius: 1.768vh;
          background: rgba(118, 118, 128, 0.2);
          box-shadow: inset 0 0.074vh 0 rgba(255, 255, 255, 0.08);
          transition: background-color 0.35s ease;
        }
        body #app .iph18-dragy__tile_0 { left: 1.179vh; }
        body #app .iph18-dragy__tile_1 { left: 10.607vh; }
        body #app .iph18-dragy__tile_2 { left: 20.035vh; }
        body #app .iph18-dragy__tile-label {
          position: absolute;
          left: 1.031vh;
          top: 0.884vh;
          width: 6.629vh;
          height: 1.326vh;
          color: rgba(235, 235, 245, 0.6);
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.022vh;
          line-height: 1.326vh;
          white-space: nowrap;
        }
        body #app .iph18-dragy__tile-value {
          position: absolute;
          left: 1.031vh;
          top: 3.241vh;
          width: 7.071vh;
          height: 2.504vh;
          color: rgba(235, 235, 245, 0.3);
          font-size: 1.915vh;
          font-weight: 700;
          letter-spacing: -0.015vh;
          line-height: 2.504vh;
          white-space: nowrap;
          transition: color 0.3s ease;
        }
        body #app .iph18-dragy__tile_done {
          background: rgba(10, 132, 255, 0.32);
          animation: iph18-dragy-pop 0.45s ease;
        }
        body #app .iph18-dragy__tile_done .iph18-dragy__tile-value {
          color: #fff;
        }
        body #app .iph18-dragy__tile_done .iph18-dragy__tile-label {
          color: #5ac8fa;
        }
        @keyframes iph18-dragy-pop {
          0% { transform: scale(1); }
          40% { transform: scale(1.09); }
          100% { transform: scale(1); }
        }
        body #app .iph18-dragy__row {
          box-sizing: border-box;
          position: absolute;
          left: 1.179vh;
          top: 40.659vh;
          width: 27.253vh;
          height: 4.125vh;
          border-radius: 1.768vh;
          background: rgba(118, 118, 128, 0.2);
          box-shadow: inset 0 0.074vh 0 rgba(255, 255, 255, 0.08);
        }
        body #app .iph18-dragy__row-label {
          position: absolute;
          left: 1.326vh;
          top: 1.252vh;
          width: 11.785vh;
          height: 1.62vh;
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
          white-space: nowrap;
        }
        body #app .iph18-dragy__row-value {
          position: absolute;
          left: 13.995vh;
          top: 1.252vh;
          width: 11.932vh;
          height: 1.62vh;
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
          line-height: 1.62vh;
          text-align: right;
          white-space: nowrap;
        }
        body #app .iph18-dragy__hint {
          position: absolute;
          left: 1.768vh;
          top: 46.846vh;
          width: 26.074vh;
          height: 2.652vh;
          color: rgba(235, 235, 245, 0.6);
          font-size: 0.958vh;
          font-weight: 400;
          letter-spacing: 0.022vh;
          line-height: 1.326vh;
          text-align: center;
        }
        body #app .iph18-dragy__button {
          position: absolute;
          left: 1.179vh;
          top: 56.716vh;
          width: 27.253vh;
          height: 3.977vh;
          border-radius: 1.989vh;
          background: #0a84ff;
          color: #fff;
          cursor: pointer;
          font-size: 1.252vh;
          font-weight: 600;
          line-height: 3.977vh;
          text-align: center;
          white-space: nowrap;
          transition: background-color 0.25s ease, transform 0.15s ease;
        }
        body #app .iph18-dragy__button:hover {
          background: #2a94ff;
        }
        body #app .iph18-dragy__button:active {
          transform: scale(0.97);
        }
        body #app .iph18-dragy_wait .iph18-dragy__button,
        body #app .iph18-dragy_armed .iph18-dragy__button,
        body #app .iph18-dragy_running .iph18-dragy__button {
          background: rgba(118, 118, 128, 0.32);
        }
        body #app .iph18-dragy_wait .iph18-dragy__button:hover,
        body #app .iph18-dragy_armed .iph18-dragy__button:hover,
        body #app .iph18-dragy_running .iph18-dragy__button:hover {
          background: rgba(118, 118, 128, 0.46);
        }
        body #app .iph18-dragy_wait .iph18-dragy__status-dot {
          background: #ff4245;
        }
        body #app .phone .calls,
        body #app .phone .messages {
          border-radius: 0;
          background: #fff;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
        }
        body #app .phone .calls .scrollable-container__rail_y,
        body #app .phone .messages .scrollable-container__rail_y {
          right: 0.221vh;
          width: 0.221vh;
          border-radius: 0.11vh;
        }
        body #app .phone .calls .scrollable-container__rail-background,
        body #app .phone .messages .scrollable-container__rail-background {
          background: none;
        }
        body #app .phone .calls .scrollable-container-thumb,
        body #app .phone .messages .scrollable-container-thumb {
          border-radius: 0.11vh;
          background: rgba(60, 60, 67, 0.3);
        }
        body #app .phone .calls .modal,
        body #app .phone .messages .modal {
          left: 0;
          top: -4.4vh;
          right: 0;
          bottom: -1.9vh;
          width: 29.61vh;
          height: 64.334vh;
          border-radius: 4.2vh;
          background: rgba(0, 0, 0, 0.2);
          transform: none;
        }
        body #app .phone .modal_theme-light .modal__overlay {
          padding: 0;
        }
        body #app .phone .modal_theme-light .modal__content {
          box-sizing: border-box;
          width: 22.097vh;
          min-width: 22.097vh;
          max-width: 22.097vh;
          border: none;
          border-radius: 2.504vh;
          background: #ebebeb;
          box-shadow: 0 0.737vh 2.946vh rgba(0, 0, 0, 0.2), inset 0 0 0 0.074vh rgba(255, 255, 255, 0.55);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
        }
        body #app .phone .modal_theme-light.modal_bottom .modal__overlay {
          padding: 0 0.442vh 0.442vh;
        }
        body #app .phone .modal_theme-light.modal_bottom .modal__content {
          width: 28.726vh;
          min-width: 28.726vh;
          max-width: 28.726vh;
          border-radius: 2.799vh 2.799vh 3.683vh 3.683vh;
          background: #f6f6f8;
          box-shadow: 0 -0.147vh 2.21vh rgba(0, 0, 0, 0.12), inset 0 0 0 0.074vh rgba(255, 255, 255, 0.6);
        }
        body #app .phone .modal_theme-light .modal__header {
          padding: 1.62vh 1.62vh 0;
          box-shadow: none;
        }
        body #app .phone .modal_theme-light .modal__title {
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
          text-transform: none;
        }
        body #app .phone .phone-button {
          --icon-size: 1.326vh;
          --text-color: #000;
          --background: rgba(120, 120, 128, 0.16);
          --shadow: none;
          box-sizing: border-box;
          height: 3.536vh;
          padding: 0 1.473vh;
          border: none;
          border-radius: 1.768vh;
          background-color: rgba(120, 120, 128, 0.16);
          box-shadow: none;
          transition: background-color 0.2s ease, opacity 0.2s ease, transform 0.15s ease;
        }
        body #app .phone .phone-button:hover {
          background-color: rgba(120, 120, 128, 0.28) !important;
        }
        body #app .phone .phone-button:active {
          transform: scale(0.97);
        }
        body #app .phone .phone-button__icon {
          margin-right: 0.442vh;
        }
        body #app .phone .phone-button__content {
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
          text-transform: none;
        }
        body #app .phone .phone-button.black {
          --text-color: #fff;
          --background: #0088ff;
          border: none;
          background-color: #0088ff;
        }
        body #app .phone .phone-button.black:hover {
          background-color: #0a78dc !important;
        }
        body #app .phone .phone-button.green {
          --text-color: #fff;
          --background: #34c759;
          border: none;
          background-color: #34c759;
        }
        body #app .phone .phone-button.green:hover {
          background-color: #2db34f !important;
        }
        body #app .phone .phone-button.block-contact__btn-black,
        body #app .phone .phone-button.add-to-black-list__btn-black,
        body #app .phone .phone-button.messages-block-contact__btn-black {
          --text-color: #ff383c;
          --background: rgba(120, 120, 128, 0.16);
          background-color: rgba(120, 120, 128, 0.16);
        }
        body #app .phone .phone-button.block-contact__btn-black:hover,
        body #app .phone .phone-button.add-to-black-list__btn-black:hover,
        body #app .phone .phone-button.messages-block-contact__btn-black:hover {
          background-color: rgba(255, 56, 60, 0.18) !important;
        }
        body #app .phone .phone-button.disabled,
        body #app .phone .phone-button.disabled.add-to-black-list__btn-black,
        body #app .phone .phone-button.disabled.block-contact__btn-black {
          --text-color: rgba(60, 60, 67, 0.3);
          --background: rgba(120, 120, 128, 0.12);
          border: none;
          border-radius: 1.841vh;
          background: rgba(120, 120, 128, 0.12);
          box-shadow: none;
          opacity: 1;
        }
        body #app .phone .phone-input {
          box-sizing: border-box;
          height: 3.83vh;
          border: none;
          border-radius: 1.915vh;
          background: rgba(120, 120, 128, 0.16);
          box-shadow: none;
          color: rgba(60, 60, 67, 0.3);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .phone-input:hover {
          background: rgba(120, 120, 128, 0.2);
        }
        body #app .phone .phone-input.focused {
          border: none;
          background: rgba(120, 120, 128, 0.16);
          box-shadow: 0 0 0 0.147vh rgba(0, 136, 255, 0.45);
        }
        body #app .phone .phone-input-wrapper,
        body #app .phone .phone-input-wrapper-2,
        body #app .phone .phone-input.enetered .phone-input-wrapper,
        body #app .phone .phone-input.enetered .phone-input-wrapper-2 {
          border: none;
          border-radius: 1.915vh;
        }
        body #app .phone .phone-input input {
          box-sizing: border-box;
          height: 3.83vh;
          padding: 1.105vh 1.326vh;
          border-radius: 1.915vh;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .phone-input__placeholder {
          left: 1.326vh;
          top: 1.105vh;
          color: rgba(60, 60, 67, 0.3);
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .phone-avatar-wrapper {
          align-items: center;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
          font-weight: 400;
        }
        body #app .phone .phone-avatar-wrapper .avatar {
          box-sizing: border-box;
          width: 4.419vh;
          height: 4.419vh;
          border: none;
          border-radius: 2.21vh;
          background: linear-gradient(180deg, #a5abb8 0%, #858994 100%);
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.915vh;
          font-style: normal;
          font-weight: 600;
        }
        body #app .phone .phone-avatar-wrapper .details {
          margin-left: 1.031vh;
        }
        body #app .phone .phone-avatar-wrapper .details .number {
          color: rgba(60, 60, 67, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
          letter-spacing: 0.015vh;
          line-height: 1.473vh;
        }
        body #app .phone .phone-avatar-wrapper .details .number svg {
          width: 1.031vh;
          height: 1.031vh;
          margin-right: 0.368vh;
          color: rgba(60, 60, 67, 0.6);
        }
        body #app .phone .phone-avatar-wrapper .details .name {
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.62vh;
          font-style: normal;
          font-weight: 700;
          letter-spacing: -0.019vh;
          line-height: 2.062vh;
          text-transform: none;
        }
        body #app .phone .calls .phone-action-button__icon,
        body #app .phone .messages .phone-action-button__icon {
          box-sizing: border-box;
          width: 2.652vh;
          height: 2.652vh;
          border-radius: 1.326vh !important;
          background: rgba(120, 120, 128, 0.12);
          box-shadow: none;
          transition: background-color 0.2s ease;
        }
        body #app .phone .calls .phone-action-button .widget-wrapper__borders,
        body #app .phone .calls .phone-action-button .widget-wrapper__light,
        body #app .phone .calls .phone-action-button .hover-wrapper__lignt-container,
        body #app .phone .messages .phone-action-button .widget-wrapper__borders,
        body #app .phone .messages .phone-action-button .widget-wrapper__light,
        body #app .phone .messages .phone-action-button .hover-wrapper__lignt-container {
          display: none;
        }
        body #app .phone .calls .phone-action-button .widget-wrapper__icon,
        body #app .phone .messages .phone-action-button .widget-wrapper__icon {
          width: 2.652vh;
          height: 2.652vh;
        }
        body #app .phone .calls .phone-action-button:hover .phone-action-button__icon,
        body #app .phone .messages .phone-action-button:hover .phone-action-button__icon {
          background: rgba(120, 120, 128, 0.24);
        }
        body #app .phone .calls .calls-button:hover .phone-action-button__icon-wrapper > *,
        body #app .phone .messages .calls-button:hover .phone-action-button__icon-wrapper > * {
          filter: none;
        }
        body #app .phone .calls-content {
          box-sizing: border-box;
          flex-grow: 0;
          flex-shrink: 0;
          flex-basis: auto;
          width: 29.61vh;
          height: 52.444vh;
        }
        body #app .phone .calls h2 {
          box-sizing: border-box;
          height: 2.504vh;
          margin: 0.589vh 1.179vh 0.442vh;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 2.062vh;
          font-style: normal;
          font-weight: 700;
          letter-spacing: 0.028vh;
          line-height: 2.504vh;
          text-transform: none;
        }
        body #app .phone .calls .header-actions {
          right: 1.179vh;
          top: 0.516vh;
        }
        body #app .phone .calls-recent .scrollable-container,
        body #app .phone .calls-contacts .scrollable-container,
        body #app .phone .calls-black-list .scrollable-container {
          margin: 0;
          padding: 0;
        }
        body #app .phone .calls .contact-wrapper {
          --contact-info-color: rgba(60, 60, 67, 0.6);
          box-sizing: border-box;
          position: relative;
          flex-direction: row;
          width: 29.61vh;
          height: 4.419vh;
          margin: 0;
          transition: background-color 0.2s ease;
        }
        body #app .phone .calls .contact-wrapper:last-child {
          margin-bottom: 0.884vh;
        }
        body #app .phone .calls .contact-wrapper:hover {
          --contact-info-color: #0088ff;
          background-color: rgba(120, 120, 128, 0.08);
        }
        body #app .phone .calls .contact-wrapper::after {
          content: "";
          position: absolute;
          left: 5.009vh;
          top: 4.368vh;
          width: 24.601vh;
          height: 0.052vh;
          background: rgba(0, 0, 0, 0.12);
        }
        body #app .phone .calls .contact-wrapper .contact {
          box-sizing: border-box;
          position: relative;
          height: 4.419vh;
          padding: 0.663vh 0.295vh 0.663vh 5.009vh;
          border-radius: 0;
          background: none;
          box-shadow: none;
        }
        body #app .phone .calls .contact-wrapper:hover .contact {
          background: none;
        }
        body #app .phone .calls .contact-wrapper .contact::before {
          content: "";
          position: absolute;
          left: 1.179vh;
          top: 0.737vh;
          width: 2.946vh;
          height: 2.946vh;
          border-radius: 1.473vh;
          background: url("") 0 0 / 100% 100% no-repeat;
        }
        body #app .phone .calls .contact-wrapper .contact h5 {
          height: 1.62vh;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
        }
        body #app .phone .calls .contact-wrapper.missed .contact h5 {
          color: #ff383c;
        }
        body #app .phone .calls .contact-wrapper .contact .contact-info {
          height: 1.473vh;
          margin-top: 0;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.105vh;
          font-style: normal;
          font-weight: 400;
          letter-spacing: 0.015vh;
          line-height: 1.473vh;
          text-transform: none;
        }
        body #app .phone .calls .contact-wrapper .contact .contact-info svg {
          width: 0.958vh;
          height: 0.958vh;
          margin-right: 0.368vh;
        }
        body #app .phone .calls .contact-wrapper .action-button {
          box-sizing: border-box;
          width: 2.652vh;
          height: 2.652vh;
          margin: 0.884vh 1.179vh 0.884vh 0.589vh;
          border: none;
          border-radius: 1.326vh;
          background: rgba(120, 120, 128, 0.12);
          box-shadow: none;
          opacity: 1;
        }
        body #app .phone .calls .contact-wrapper .action-button svg {
          width: 1.252vh;
          height: 1.252vh;
          color: #0088ff;
        }
        body #app .phone .calls .contact-wrapper .action-button:hover {
          background: #0088ff;
        }
        body #app .phone .calls .contact-wrapper .action-button:hover svg {
          width: 1.252vh;
          height: 1.252vh;
          color: #fff;
        }
        body #app .phone .calls .contact-wrapper.backlist .action-button {
          background: rgba(255, 56, 60, 0.14);
          box-shadow: none;
        }
        body #app .phone .calls .contact-wrapper.backlist .action-button svg {
          color: #ff383c;
        }
        body #app .phone .calls .contact-wrapper.backlist .action-button:hover {
          background: #ff383c;
        }
        body #app .phone .calls .contact-wrapper.backlist .action-button:hover svg {
          color: #fff;
        }
        body #app .phone .calls-tabs {
          box-sizing: border-box;
          position: absolute;
          left: 3.02vh;
          top: 52.886vh;
          width: 23.57vh;
          height: 4.567vh;
          padding: 0.295vh;
          border-radius: 2.283vh;
          background: rgba(255, 255, 255, 0.86);
          box-shadow: 0 0.589vh 2.946vh rgba(0, 0, 0, 0.14), 0 0 0 0.052vh rgba(0, 0, 0, 0.06), inset 0 0.074vh 0 rgba(255, 255, 255, 0.9);
          flex-direction: row;
          z-index: 5;
        }
        body #app .phone .calls-tabs .tab {
          box-sizing: border-box;
          position: relative;
          flex-shrink: 0;
          width: 5.745vh;
          height: 3.977vh;
          margin: 0;
          border-radius: 1.989vh;
          transition: background-color 0.25s ease;
        }
        body #app .phone .calls-tabs .tab:hover {
          background: rgba(120, 120, 128, 0.1);
        }
        body #app .phone .calls-tabs .tab.active,
        body #app .phone .calls-tabs .tab.active:hover {
          background: rgba(120, 120, 128, 0.16);
        }
        body #app .phone .calls-tabs .tab svg {
          position: absolute;
          left: 1.989vh;
          top: 0.516vh;
          width: 1.768vh;
          height: 1.768vh;
          color: #000;
        }
        body #app .phone .calls-tabs .tab:hover svg {
          color: #000;
        }
        body #app .phone .calls-tabs .tab.active svg,
        body #app .phone .calls-tabs .tab.active:hover svg {
          color: #0088ff;
        }
        body #app .phone .calls-tabs .tab::after {
          position: absolute;
          left: 0;
          top: 2.504vh;
          width: 5.745vh;
          height: 0.958vh;
          box-sizing: border-box;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 0.737vh;
          font-style: normal;
          font-weight: 600;
          letter-spacing: 0.022vh;
          line-height: 0.958vh;
          white-space: nowrap;
        }
        body #app .phone .calls-tabs .tab.active::after {
          color: #0088ff;
        }
        body #app .phone .calls-tabs .tab:nth-child(1)::after {
          content: "Недавние";
          padding-left: 1.068vh;
        }
        body #app .phone .calls-tabs .tab:nth-child(2)::after {
          content: "Контакты";
          padding-left: 1.12vh;
        }
        body #app .phone .calls-tabs .tab:nth-child(3)::after {
          content: "Клавиши";
          padding-left: 1.237vh;
        }
        body #app .phone .calls-tabs .tab:nth-child(4)::after {
          content: "Блок";
          padding-left: 1.989vh;
        }
        body #app .phone .calls-keyboard .calls-keyboard-display {
          box-sizing: border-box;
          flex-grow: 0;
          flex-shrink: 0;
          flex-basis: auto;
          width: 29.61vh;
          height: 22.981vh;
        }
        body #app .phone .calls-number-output {
          height: 3.536vh;
          margin-top: 7.071vh;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 2.799vh;
          font-weight: 400;
          letter-spacing: 0.029vh;
          line-height: 3.536vh;
        }
        body #app .phone .calls-number-output .remove-button {
          right: 1.473vh;
          top: 0.442vh;
        }
        body #app .phone .calls-keyboard .calls-keyboard-display .calls-keyboard-contact-hint {
          top: 11.049vh;
          color: #0088ff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.105vh;
          font-weight: 400;
          letter-spacing: 0.015vh;
          line-height: 1.473vh;
        }
        body #app .phone .calls-keyboard .calls-keyboard-display .calls-keyboard-hint {
          bottom: 8.839vh;
          max-width: 19.887vh;
          color: rgba(60, 60, 67, 0.6);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .calls-keyboard .calls-keyboard-display .calls-keyboard-hint.inactive {
          bottom: 0.884vh;
          color: rgba(60, 60, 67, 0.3);
          font-size: 0.958vh;
          font-weight: 400;
          letter-spacing: 0.022vh;
          line-height: 1.326vh;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys {
          box-sizing: border-box;
          width: 21.066vh;
          margin: 0 4.272vh 1.768vh;
          justify-content: flex-start;
          align-content: flex-start;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key {
          box-sizing: border-box;
          flex-shrink: 0;
          width: 5.745vh;
          height: 5.745vh;
          margin: 1.179vh 1.915vh 0 0;
          border: none;
          border-radius: 2.873vh;
          background: #e5e5ea;
          box-shadow: none;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 2.652vh;
          font-weight: 400;
          line-height: 3.241vh;
          transition: background-color 0.15s ease, transform 0.15s ease;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key:nth-child(3n) {
          margin-right: 0;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key:hover {
          background-color: #c7c7cc;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key:active {
          background-color: #aeaeb2;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key svg {
          width: 2.504vh;
          height: 2.504vh;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key svg {
          color: #0088ff;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key.call {
          border: none;
          background: #34c759;
          box-shadow: none;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key.call:hover {
          background-color: #2db34f;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key.call:active {
          background-color: #248a3d;
        }
        body #app .phone .calls-keyboard .calls-keyboard-keys .calls-keyboard-key.call svg {
          color: #fff;
        }
        body #app .phone .contact-preview {
          box-sizing: border-box;
          padding: 1.179vh 1.179vh 2.504vh;
        }
        body #app .phone .contact-preview__header {
          height: 3.241vh;
          margin-bottom: 0.884vh;
        }
        body #app .phone .contact-preview__header-back-btn {
          box-sizing: border-box;
          width: 3.241vh;
          height: 3.241vh;
          padding: 0;
          border-radius: 1.62vh;
          background: rgba(120, 120, 128, 0.12) url("") 46% 50% / 1.62vh 1.62vh no-repeat;
          transition: background-color 0.2s ease;
        }
        body #app .phone .contact-preview__header-back-btn:hover {
          background-color: rgba(120, 120, 128, 0.24);
        }
        body #app .phone .contact-preview__header-back-btn .phone-action-button__icon,
        body #app .phone .contact-preview__header-back-btn .phone-action-button__text {
          display: none;
        }
        body #app .phone .calls .contact-preview__header .calls-button {
          width: 3.241vh;
          height: 3.241vh;
        }
        body #app .phone .calls .contact-preview__header .calls-button .phone-action-button__icon,
        body #app .phone .calls .contact-preview__header .calls-button .widget-wrapper__icon {
          width: 3.241vh;
          height: 3.241vh;
          border-radius: 1.62vh !important;
        }
        body #app .phone .contact-preview__divider {
          height: 0.052vh;
          margin: 1.179vh 0;
          background: rgba(0, 0, 0, 0.12);
        }
        body #app .phone .contact-preview__buttons-container {
          margin-top: 0.589vh;
        }
        body #app .phone .contact-preview__buttons-container .phone-button {
          margin-right: 0.589vh;
        }
        body #app .phone .contact-preview__buttons-container .phone-button:last-child {
          margin-right: 0;
        }
        body #app .phone .contact-preview__buttons-container .phone-button:nth-child(2) {
          --text-color: #ff383c;
          --background: rgba(255, 56, 60, 0.14);
          background-color: rgba(255, 56, 60, 0.14);
        }
        body #app .phone .contact-preview__buttons-container .phone-button:nth-child(2):hover {
          background-color: rgba(255, 56, 60, 0.24) !important;
        }
        body #app .phone .add-contact,
        body #app .phone .add-to-black-list {
          box-sizing: border-box;
          padding: 1.179vh 1.031vh 1.031vh;
        }
        body #app .phone .block-contact {
          box-sizing: border-box;
          padding: 1.179vh 1.031vh 1.031vh;
        }
        body #app .phone .block-contact .phone-avatar-wrapper {
          padding: 0 0.589vh 0.589vh;
        }
        body #app .phone .add-contact .phone-button,
        body #app .phone .add-to-black-list .phone-button,
        body #app .phone .block-contact .phone-button {
          margin-top: 0.589vh;
        }
        body #app .phone .add-contact .phone-input + .phone-button,
        body #app .phone .add-to-black-list .phone-input + .phone-button {
          margin-top: 1.179vh;
        }
        body #app .phone .fullscreen-call {
          box-sizing: border-box;
          left: 0;
          top: 0;
          right: 0;
          bottom: 0;
          width: 29.61vh;
          height: 64.334vh;
          justify-content: flex-start;
          border-radius: 4.2vh;
          background: linear-gradient(180deg, #474e62 0%, #272a34 46%, #0d0e12 100%);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
        }
        body #app .phone .fullscreen-call__gradient {
          left: 0;
          width: 29.61vh;
          height: 64.334vh;
          transform: none;
        }
        body #app .phone .fullscreen-call__gradient_incomingCall {
          background: radial-gradient(circle at 50% 0, rgba(48, 209, 88, 0.3), rgba(48, 209, 88, 0) 26vh);
        }
        body #app .phone .fullscreen-call__gradient_outgoingCall {
          background: radial-gradient(circle at 50% 0, rgba(255, 255, 255, 0.18), rgba(255, 255, 255, 0) 26vh);
        }
        body #app .phone .fullscreen-call__avatar {
          box-sizing: border-box;
          flex-shrink: 0;
          width: 7.66vh;
          height: 7.66vh;
          margin: 10.017vh 0 1.326vh;
          border: none;
          border-radius: 3.83vh;
          background: linear-gradient(180deg, #a5abb8 0%, #858994 100%);
          z-index: 2;
        }
        body #app .phone .fullscreen-call__avatar .avatar__text {
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 3.388vh;
          font-style: normal;
          font-weight: 600;
          line-height: 4.125vh;
        }
        body #app .phone .fullscreen-call__text {
          margin-bottom: 0.589vh;
          z-index: 2;
        }
        body #app .phone .fullscreen-call .call-number,
        body #app .phone .modal-call .call-number {
          color: rgba(235, 235, 245, 0.6);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .fullscreen-call .call-number__icon,
        body #app .phone .modal-call .call-number__icon {
          width: 1.105vh;
          height: 1.105vh;
          margin-right: 0.368vh;
          opacity: 0.6;
        }
        body #app .phone .fullscreen-call__text-name {
          margin-top: 0.147vh;
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 2.357vh;
          font-style: normal;
          font-weight: 600;
          letter-spacing: 0.028vh;
          line-height: 2.946vh;
          text-transform: none;
        }
        body #app .phone .fullscreen-call__status {
          margin-bottom: 0;
          padding: 0;
          border-radius: 0;
          background: none;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
          z-index: 2;
        }
        body #app .phone .fullscreen-call__status-text {
          color: rgba(235, 235, 245, 0.6);
        }
        body #app .phone .fullscreen-call__status-time {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 500;
          letter-spacing: 0.044vh;
        }
        body #app .phone .fullscreen-call__buttons {
          position: absolute;
          left: 14.805vh;
          top: 52.738vh;
          width: 0;
          height: 0;
          z-index: 2;
        }
        body #app .phone .fullscreen-call__accept-button,
        body #app .phone .fullscreen-call__block-button,
        body #app .phone .fullscreen-call__decline-button {
          left: -2.762vh;
          top: -2.762vh;
          width: 5.524vh;
          height: 5.524vh;
        }
        body #app .phone .fullscreen-call__block-button {
          transform: translateX(-7.66vh);
        }
        body #app .phone .fullscreen-call__accept-button {
          transform: translateX(7.66vh);
        }
        body #app .phone .fullscreen-call .button__content,
        body #app .phone .modal-call .button__content {
          border: none;
          border-radius: 50%;
          box-shadow: none;
          overflow: visible;
          transition: background-color 0.2s ease, transform 0.15s ease;
        }
        body #app .phone .fullscreen-call .button:active .button__content,
        body #app .phone .modal-call .button:active .button__content {
          transform: scale(0.94);
        }
        body #app .phone .fullscreen-call .button__shadow,
        body #app .phone .modal-call .button__shadow {
          display: none;
        }
        body #app .phone .fullscreen-call .button__icon {
          width: 52%;
          height: 52%;
        }
        body #app .phone .fullscreen-call .button_decline .button__content,
        body #app .phone .modal-call .button_decline .button__content {
          background: #ff4245;
          box-shadow: none;
        }
        body #app .phone .fullscreen-call .button_accept .button__content,
        body #app .phone .modal-call .button_accept .button__content {
          background: #30d158;
          box-shadow: none;
        }
        body #app .phone .fullscreen-call .button_block .button__content,
        body #app .phone .modal-call .button_block .button__content {
          border: none;
          background: rgba(255, 255, 255, 0.18);
          box-shadow: none;
        }
        body #app .phone .fullscreen-call .button_block:hover .button__content {
          background: rgba(255, 255, 255, 0.28);
        }
        body #app .phone .fullscreen-call__accept-button::after,
        body #app .phone .fullscreen-call__block-button::after,
        body #app .phone .fullscreen-call__decline-button::after {
          position: absolute;
          top: 6.114vh;
          height: 1.326vh;
          color: rgba(255, 255, 255, 0.85);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 0.958vh;
          font-style: normal;
          font-weight: 400;
          letter-spacing: 0.022vh;
          line-height: 1.326vh;
          white-space: nowrap;
        }
        body #app .phone .fullscreen-call__decline-button::after {
          content: "Сбросить";
          left: 0.611vh;
        }
        body #app .phone .fullscreen-call__accept-button::after {
          content: "Принять";
          left: 0.891vh;
        }
        body #app .phone .fullscreen-call__block-button::after {
          content: "В блок";
          left: 1.296vh;
        }
        body #app .phone .modal-call {
          box-sizing: border-box;
          border: none;
          border-radius: 2.504vh;
          background: rgba(28, 28, 30, 0.96);
          box-shadow: 0 0.737vh 2.652vh rgba(0, 0, 0, 0.3);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
        }
        body #app .phone .modal-call_vertical {
          width: 28.431vh;
          margin-top: 0.442vh;
          border-radius: 2.504vh;
        }
        body #app .phone .modal-call_vertical .modal-call__content {
          box-sizing: border-box;
          padding: 0.884vh 1.031vh;
        }
        body #app .phone .modal-call_block {
          box-shadow: 0 0.737vh 2.652vh rgba(0, 0, 0, 0.3), inset 0 0 0 0.11vh #ff4245;
        }
        body #app .phone .modal-call .avatar_small {
          box-sizing: border-box;
          width: 3.536vh;
          height: 3.536vh;
          border: none;
          border-radius: 1.768vh;
          background: linear-gradient(180deg, #a5abb8 0%, #858994 100%);
        }
        body #app .phone .modal-call .avatar_small .avatar__text {
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.62vh;
          font-style: normal;
          font-weight: 600;
        }
        body #app .phone .modal-call__avatar {
          margin-right: 0.884vh;
        }
        body #app .phone .modal-call__text-name {
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
          text-transform: none;
        }
        body #app .phone .modal-call__text-time {
          color: rgba(235, 235, 245, 0.6);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.105vh;
          font-weight: 400;
          line-height: 1.473vh;
        }
        body #app .phone .modal-call__text-block {
          color: #ff4245;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 0.958vh;
          font-style: normal;
          font-weight: 600;
          letter-spacing: 0.022vh;
          line-height: 1.326vh;
        }
        body #app .phone .modal-call .button__text {
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.105vh;
          font-style: normal;
          font-weight: 600;
        }
        body #app .phone .modal-call__actions {
          border-radius: 0 0 2.504vh 2.504vh;
          background: rgba(255, 255, 255, 0.06);
        }
        body #app .phone .fullscreen-call .modal {
          left: 0;
          top: 0;
          right: 0;
          bottom: 0;
          width: 29.61vh;
          height: 64.334vh;
          border-radius: 4.2vh;
          background: rgba(0, 0, 0, 0.48);
          transform: none;
        }
        body #app .phone .fullscreen-call .modal__overlay {
          padding: 0;
        }
        body #app .phone .fullscreen-call .modal__content {
          box-sizing: border-box;
          width: 22.097vh;
          min-width: 22.097vh;
          max-width: 22.097vh;
          border: none;
          border-radius: 2.504vh;
          background: #2c2c2e;
          box-shadow: 0 0.737vh 2.946vh rgba(0, 0, 0, 0.4);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
        }
        body #app .phone .fullscreen-call .modal__header {
          padding: 1.62vh 1.62vh 0;
          box-shadow: none;
        }
        body #app .phone .fullscreen-call .modal__title {
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
          text-transform: none;
        }
        body #app .phone .fullscreen-call .modal-block {
          box-sizing: border-box;
          padding: 1.179vh 1.031vh 1.031vh;
        }
        body #app .phone .fullscreen-call .modal-block .phone-avatar-wrapper {
          padding: 0 0.589vh 0.589vh;
          color: #fff;
        }
        body #app .phone .fullscreen-call .modal-block .phone-avatar-wrapper .details .number,
        body #app .phone .fullscreen-call .modal-block .phone-avatar-wrapper .details .number svg {
          color: rgba(235, 235, 245, 0.6);
        }
        body #app .phone .fullscreen-call .modal-block__btn {
          height: 3.536vh;
          margin-top: 0.589vh;
        }
        body #app .phone .fullscreen-call .modal-block .main-button__component {
          border-radius: 1.768vh !important;
          box-shadow: none;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          text-transform: none;
        }
        body #app .phone .fullscreen-call .modal-block .main-button__shadow,
        body #app .phone .fullscreen-call .modal-block .widget-wrapper__borders,
        body #app .phone .fullscreen-call .modal-block .widget-wrapper__light,
        body #app .phone .fullscreen-call .modal-block .hover-wrapper__lignt-container {
          display: none;
        }
        body #app .phone .fullscreen-call .modal-block .main-button__text {
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
          text-transform: none;
        }
        body #app .phone .fullscreen-call .modal-block .main-button_red {
          --color: #ff4245;
          --active-color: #ff4245;
          --background-color: rgba(120, 120, 128, 0.36);
          --active-background-color: rgba(255, 66, 69, 0.3);
        }
        body #app .phone .fullscreen-call .modal-block .main-button_dark {
          --background-color: rgba(120, 120, 128, 0.36);
          --active-background-color: rgba(120, 120, 128, 0.5);
        }
        body #app .phone .fullscreen-call .avatar__active-border,
        body #app .phone .modal-call .avatar__active-border {
          display: none;
        }
        body #app .phone .fullscreen-call .avatar_active,
        body #app .phone .modal-call .avatar_active {
          box-shadow: 0 0 0 0.221vh #30d158, 0 0 1.768vh rgba(48, 209, 88, 0.45);
        }
        body #app .phone .fullscreen-call .avatar__animated-lines-line,
        body #app .phone .modal-call .avatar__animated-lines-line {
          background: #fff;
        }
        body #app .phone .messages {
          box-sizing: border-box;
          padding: 0;
          overflow: visible;
        }
        body #app .phone .messages-list {
          box-sizing: border-box;
          flex-grow: 0;
          flex-shrink: 0;
          flex-basis: auto;
          width: 29.61vh;
          height: 58.041vh;
        }
        body #app .phone .messages-list__wrap {
          width: 29.61vh;
        }
        body #app .phone .messages-header {
          box-sizing: border-box;
          height: 2.504vh;
          margin: 0.589vh 1.179vh 0.442vh;
        }
        body #app .phone .messages-title {
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 2.062vh;
          font-style: normal;
          font-weight: 700;
          letter-spacing: 0.028vh;
          line-height: 2.504vh;
          text-transform: none;
        }
        body #app .phone .messages-dialogs {
          width: 29.61vh;
          max-height: 54.211vh;
          margin-top: 0;
        }
        body #app .phone .messages-list__item {
          box-sizing: border-box;
          position: relative;
          flex-direction: row;
          width: 29.61vh;
          height: 5.598vh;
          min-height: 5.598vh;
          margin: 0;
          padding: 0;
          border-radius: 0;
          background: none;
          box-shadow: none;
          transition: background-color 0.2s ease;
        }
        body #app .phone .messages-list__item:first-child {
          margin-top: 0;
        }
        body #app .phone .messages-list__item:hover {
          background: rgba(120, 120, 128, 0.08);
        }
        body #app .phone .messages-list__item::before {
          content: "";
          position: absolute;
          left: 1.62vh;
          top: 1.105vh;
          width: 3.388vh;
          height: 3.388vh;
          border-radius: 1.694vh;
          background: url("") 0 0 / 100% 100% no-repeat;
        }
        body #app .phone .messages-list__item.new::after {
          content: "";
          position: absolute;
          left: 0.516vh;
          top: 2.431vh;
          width: 0.737vh;
          height: 0.737vh;
          border-radius: 0.368vh;
          background: #0088ff;
        }
        body #app .phone .messages-list__item--data {
          box-sizing: border-box;
          position: relative;
          height: 5.598vh;
          margin-left: 0;
          padding: 1.105vh 0.589vh 0 5.893vh;
        }
        body #app .phone .messages-list__item--data::after {
          content: "";
          position: absolute;
          left: 5.893vh;
          top: 5.546vh;
          width: 23.717vh;
          height: 0.052vh;
          background: rgba(0, 0, 0, 0.12);
        }
        body #app .phone .messages-list__item--data .name {
          height: 1.62vh;
          overflow: hidden;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
          text-overflow: ellipsis;
          white-space: nowrap;
        }
        body #app .phone .messages-list__item--data .text,
        body #app .phone .messages-list__item:hover .messages-list__item--data .text {
          display: block;
          height: 1.473vh;
          margin-top: 0.147vh;
          overflow: hidden;
          color: rgba(60, 60, 67, 0.6);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.105vh;
          font-style: normal;
          font-weight: 400;
          letter-spacing: 0.015vh;
          line-height: 1.473vh;
          text-overflow: ellipsis;
          white-space: nowrap;
        }
        body #app .phone .messages-list__item .messages-list__item--data .open-chat,
        body #app .phone .messages-list__item:hover .messages-list__item--data .open-chat {
          display: none;
        }
        body #app .phone .messages-list__item--info {
          box-sizing: border-box;
          flex-shrink: 0;
          height: 5.598vh;
          padding: 1.179vh 1.179vh 0 0;
        }
        body #app .phone .messages-list__item--info .time {
          margin-bottom: 0.368vh;
          color: rgba(60, 60, 67, 0.6);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.105vh;
          font-weight: 400;
          letter-spacing: 0.015vh;
          line-height: 1.473vh;
        }
        body #app .phone .messages-list__item--info .mark-counter-count {
          box-sizing: border-box;
          min-width: 1.473vh;
          height: 1.473vh;
          padding: 0 0.442vh;
          border-radius: 0.737vh;
          background: #0088ff;
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 0.884vh;
          font-weight: 600;
          line-height: 1.473vh;
        }
        body #app .phone .messages-list__item--info .mark-counter-red-shadow,
        body #app .phone .messages-list__item--info .mark-counter-white-shadow {
          display: none;
        }
        body #app .phone .messages-list__item--info .status {
          height: 1.031vh;
          opacity: 0.55;
        }
        body #app .phone .messages .messages-add {
          box-sizing: border-box;
          position: absolute;
          right: 1.179vh;
          top: 0.221vh;
          width: 3.241vh;
          height: 3.241vh;
          margin: 0;
          padding: 0;
          border-radius: 1.62vh;
          background: rgba(120, 120, 128, 0.12) url("") 50% 50% / 1.62vh 1.62vh no-repeat;
          box-shadow: none;
          cursor: pointer;
          transition: background-color 0.2s ease;
          z-index: 1;
        }
        body #app .phone .messages .messages-add:hover {
          background-color: rgba(120, 120, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .messages .messages-add img,
        body #app .phone .messages .messages-add span,
        body #app .phone .messages .messages-add .hover-wrapper__lignt-container {
          display: none;
        }
        body #app .phone .messages-list__wrap_full {
          box-sizing: border-box;
          width: 29.61vh;
          height: 58.041vh;
          max-height: 58.041vh;
        }
        body #app .phone .messages-list__header {
          box-sizing: border-box;
          flex-shrink: 0;
          height: 3.241vh;
          margin: 0.295vh 1.179vh 0;
        }
        body #app .phone .messages-list__close {
          box-sizing: border-box;
          width: 3.241vh;
          height: 3.241vh;
          padding: 0;
          border-radius: 1.62vh;
          background: rgba(120, 120, 128, 0.12) url("") 46% 50% / 1.62vh 1.62vh no-repeat;
          cursor: pointer;
          transition: background-color 0.2s ease;
        }
        body #app .phone .messages-list__close:hover {
          background-color: rgba(120, 120, 128, 0.24);
        }
        body #app .phone .messages-list__close .phone-action-button__icon,
        body #app .phone .messages-list__close .phone-action-button__text {
          display: none;
        }
        body #app .phone .messages-list__mute {
          box-sizing: border-box;
          width: 3.241vh;
          height: 3.241vh;
          border-radius: 1.62vh;
          background: rgba(120, 120, 128, 0.12);
          box-shadow: none;
          cursor: pointer;
          transition: background-color 0.2s ease;
        }
        body #app .phone .messages-list__mute:hover {
          background: rgba(120, 120, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .messages-list__mute img {
          width: 1.473vh;
          height: 1.473vh;
        }
        body #app .phone .messages-item {
          box-sizing: border-box;
          flex-grow: 0;
          flex-shrink: 0;
          flex-basis: auto;
          width: 29.61vh;
          height: 54.506vh;
          padding-top: 3.683vh;
        }
        body #app .phone .messages-item__user {
          box-sizing: border-box;
          position: absolute;
          left: 6.703vh;
          top: 0.147vh;
          width: 16.204vh;
          height: 6.924vh;
          margin: 0;
          flex-direction: column;
          align-items: center;
        }
        body #app .phone .messages-item__user--avatar {
          box-sizing: border-box;
          flex-shrink: 0;
          width: 3.683vh;
          height: 3.683vh;
          margin-right: 0;
          border: none;
          border-radius: 1.841vh;
          background: linear-gradient(180deg, #a5abb8 0%, #858994 100%);
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.62vh;
          font-style: normal;
          font-weight: 600;
          line-height: 3.683vh;
        }
        body #app .phone .messages-item__user--avatar .online {
          right: -0.074vh;
          bottom: -0.074vh;
          width: 0.958vh;
          height: 0.958vh;
          border: 0.147vh solid #fff;
          background: #34c759;
        }
        body #app .phone .messages-item__user--data {
          width: 16.204vh;
          margin-top: 0.295vh;
        }
        body #app .phone .messages-item__user--data .name {
          width: 16.204vh;
          height: 1.326vh;
          overflow: hidden;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 0.958vh;
          font-style: normal;
          font-weight: 600;
          letter-spacing: 0.022vh;
          line-height: 1.326vh;
          text-align: center;
          text-overflow: ellipsis;
          text-transform: none;
          white-space: nowrap;
        }
        body #app .phone .messages-item__user--data .phone {
          width: 16.204vh;
          height: 1.031vh;
          justify-content: center;
          color: rgba(60, 60, 67, 0.6);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 0.81vh;
          font-weight: 400;
          letter-spacing: 0.022vh;
          line-height: 1.031vh;
        }
        body #app .phone .messages-item__user--data .phone img {
          width: 0.737vh;
          height: 0.737vh;
          margin-right: 0.221vh;
          opacity: 0.6;
        }
        body #app .phone .messages-item__list {
          box-sizing: border-box;
          width: 29.61vh;
          margin-left: 0;
          padding: 0 1.179vh 0.442vh;
          border-radius: 0;
          background-color: #fff;
          box-shadow: none;
        }
        body #app .phone .messages .messages-item__list .scrollable-container__rail_y {
          right: -0.81vh;
          margin: 0.442vh 0;
        }
        body #app .phone .messages-item__list .message {
          margin-top: 0.295vh;
        }
        body #app .phone .messages-item__list .message-container .text {
          box-sizing: border-box;
          max-width: 19.445vh;
          padding: 0.516vh 0.958vh;
          border-radius: 1.326vh;
          background-color: #e9e9eb;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .messages-item__list .message.self .message-container .text {
          max-width: 19.445vh;
          margin-left: 0.442vh;
          padding: 0.516vh 0.958vh;
          background: #0088ff;
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .messages-item__list .message .time {
          margin-left: 0.442vh;
          color: rgba(60, 60, 67, 0.6);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 0.81vh;
          font-weight: 400;
          letter-spacing: 0.022vh;
        }
        body #app .phone .messages-item__list .message.self .message-container .time {
          margin-left: 0;
          margin-right: 0;
        }
        body #app .phone .messages-item__list .message__label {
          margin: 1.031vh 0 0.589vh;
          color: rgba(60, 60, 67, 0.6);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 0.884vh;
          font-weight: 600;
          letter-spacing: 0.018vh;
          line-height: 1.179vh;
          text-transform: none;
        }
        body #app .phone .messages-item__list .message__label-line {
          display: none;
        }
        body #app .phone .messages-item__list .message__actions-item {
          box-sizing: border-box;
          margin-top: 0.442vh;
          padding: 0.589vh 1.031vh;
          border-radius: 1.179vh;
          background: rgba(0, 136, 255, 0.12);
          color: #0088ff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .messages-item__list .message__actions-item:hover {
          background: #0088ff;
          color: #fff;
        }
        body #app .phone .messages-item__input {
          box-sizing: border-box;
          flex-shrink: 0;
          width: 29.61vh;
          height: 4.125vh;
          margin-left: 0;
          padding: 0.442vh 1.179vh 0.737vh 4.419vh;
          background-color: #fff;
        }
        body #app .phone .messages-item__input-container {
          box-sizing: border-box;
          height: 2.946vh;
          padding: 0 1.031vh;
          border: 0.052vh solid rgba(0, 0, 0, 0.16);
          border-radius: 1.473vh;
          background: #fff;
          box-shadow: none;
        }
        body #app .phone .messages-item__input-container input {
          box-sizing: border-box;
          height: 2.799vh;
          padding: 0.589vh 0;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .messages-item__input-container-placeholder {
          padding: 0 1.031vh;
          color: rgba(60, 60, 67, 0.3);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .messages-item__input-buttons-container {
          box-sizing: border-box;
          flex-shrink: 0;
          width: 2.652vh;
          height: 2.652vh;
          margin-left: 0.589vh;
        }
        body #app .phone .messages-item__input-send {
          box-sizing: border-box;
          width: 2.652vh;
          height: 2.652vh;
          border-radius: 1.326vh;
          background: #0088ff url("") 50% 50% / 1.473vh 1.473vh no-repeat;
          box-shadow: none;
          transition: background-color 0.2s ease, transform 0.15s ease;
        }
        body #app .phone .messages-item__input-send:hover {
          background-color: #0a78dc;
          box-shadow: none;
        }
        body #app .phone .messages-item__input-send:active {
          transform: scale(0.92);
        }
        body #app .phone .messages-item__input-send img {
          display: none;
        }
        body #app .phone .messages-item__input-menu {
          box-sizing: border-box;
          left: -24.601vh;
          top: 0;
          width: 2.652vh;
          height: 2.652vh;
          border-radius: 1.326vh;
          background: rgba(120, 120, 128, 0.12) url("") 50% 50% / 1.473vh 1.473vh no-repeat;
          cursor: pointer;
          opacity: 1;
          transition: background-color 0.2s ease, transform 0.25s ease;
        }
        body #app .phone .messages-item__input-menu:hover {
          background-color: rgba(120, 120, 128, 0.24);
        }
        body #app .phone .messages-item__input-menu.active {
          transform: rotate(45deg);
        }
        body #app .phone .messages-item__input-menu img {
          display: none;
        }
        body #app .phone .messages__modal-menu {
          box-sizing: border-box;
          left: 0.884vh;
          bottom: 4.419vh;
          width: 19.151vh;
          height: 3.83vh;
          padding: 0;
          border-radius: 1.915vh;
          background: #fff;
          box-shadow: 0 0.589vh 2.946vh rgba(0, 0, 0, 0.16), 0 0 0 0.052vh rgba(0, 0, 0, 0.06);
          align-items: center;
          justify-content: flex-start;
        }
        body #app .phone .messages__modal-menu-bumper {
          left: 0;
          right: 0;
          bottom: -0.884vh;
          width: 4.419vh;
          height: 1.031vh;
        }
        body #app .phone .messages__send-location {
          box-sizing: border-box;
          width: 19.151vh;
          height: 3.83vh;
          padding: 0 0.737vh 0 1.326vh;
          justify-content: space-between;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .messages__send-location span {
          margin-right: 0;
        }
        body #app .phone .messages__send-location div {
          width: 2.652vh;
          height: 2.652vh;
          border-radius: 1.326vh;
          background: rgba(0, 136, 255, 0.12) url("") 50% 50% / 1.473vh 1.473vh no-repeat;
          box-shadow: none;
        }
        body #app .phone .messages__send-location img {
          display: none;
        }
        body #app .phone .messages-modal {
          left: 0;
          top: -4.4vh;
          width: 29.61vh;
          height: 64.334vh;
          border-radius: 4.2vh;
          background-color: rgba(0, 0, 0, 0.2);
        }
        body #app .phone .messages-modal__container {
          box-sizing: border-box;
          left: 3.756vh;
          top: 18.414vh;
          width: 22.097vh;
          margin-top: 0;
          padding: 1.62vh 1.031vh 1.031vh;
          border-radius: 2.504vh;
          background: #ebebeb;
          box-shadow: 0 0.737vh 2.946vh rgba(0, 0, 0, 0.2), inset 0 0 0 0.074vh rgba(255, 255, 255, 0.55);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
        }
        body #app .phone .messages-modal__container .messages-create-chat {
          text-align: left;
        }
        body #app .phone .messages-modal__container .messages-create-chat .name {
          box-sizing: border-box;
          width: 20.035vh;
          height: 1.62vh;
          margin-bottom: 0.442vh;
          padding: 0 0.589vh;
          box-shadow: none;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
          text-transform: none;
        }
        body #app .phone .messages-modal__container .messages-create-chat-input {
          height: 3.83vh;
          margin-top: 0.737vh;
        }
        body #app .phone .messages-modal__container .messages-create-chat-input input,
        body #app .phone .messages-modal__container .messages-create-chat-input input:focus {
          box-sizing: border-box;
          height: 3.83vh;
          padding: 1.105vh 1.326vh;
          border: none;
          border-radius: 1.915vh;
          background: rgba(120, 120, 128, 0.16);
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .messages-modal__container .messages-create-chat-input input:focus {
          box-shadow: 0 0 0 0.147vh rgba(0, 136, 255, 0.45);
        }
        body #app .phone .messages-modal__container .messages-create-chat-placeholder {
          padding: 1.105vh 1.326vh;
          color: rgba(60, 60, 67, 0.3);
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-weight: 400;
          line-height: 1.62vh;
        }
        body #app .phone .messages-modal__container .messages-create-chat .submit {
          box-sizing: border-box;
          position: relative;
          height: 3.536vh;
          margin-top: 1.179vh;
          padding: 0;
          border-radius: 1.768vh;
          background-color: #0088ff;
          box-shadow: none;
          transition: background-color 0.2s ease, opacity 0.2s ease;
        }
        body #app .phone .messages-modal__container .messages-create-chat .submit:hover {
          background-color: #0a78dc;
          box-shadow: none;
        }
        body #app .phone .messages-modal__container .messages-create-chat .submit img,
        body #app .phone .messages-modal__container .messages-create-chat .submit span {
          display: none;
        }
        body #app .phone .messages-modal__container .messages-create-chat .submit::after {
          content: "Создать чат";
          position: absolute;
          left: 6.46vh;
          top: 0.958vh;
          height: 1.62vh;
          color: #fff;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
          text-transform: none;
          white-space: nowrap;
        }
        body #app .phone .messages-modal__container .messages-create-chat_invalid .submit,
        body #app .phone .messages-modal__container .messages-create-chat .submit.disabled {
          background: rgba(120, 120, 128, 0.12);
          box-shadow: none;
        }
        body #app .phone .messages-modal__container .messages-create-chat_invalid .submit::after,
        body #app .phone .messages-modal__container .messages-create-chat .submit.disabled::after {
          color: rgba(60, 60, 67, 0.3);
        }
        body #app .phone .messages-modal__close {
          box-sizing: border-box;
          height: 3.536vh;
          margin-top: 0.589vh;
          padding: 0.958vh 0;
          border-radius: 1.768vh;
          background: rgba(120, 120, 128, 0.16);
          box-shadow: none;
          color: #000;
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-size: 1.252vh;
          font-style: normal;
          font-weight: 600;
          line-height: 1.62vh;
          text-align: center;
          text-transform: none;
          transition: background-color 0.2s ease;
        }
        body #app .phone .messages-modal__close:hover {
          background: rgba(120, 120, 128, 0.28);
          box-shadow: none;
          color: #000;
        }
        body #app .phone .messages-block-contact {
          box-sizing: border-box;
          padding: 1.179vh 1.031vh 1.031vh;
        }
        body #app .phone .messages-block-contact .phone-avatar-wrapper {
          padding: 0 0.589vh 0.589vh;
        }
        body #app .phone .messages-block-contact .phone-button {
          margin-top: 0.589vh;
        }
        body #app .phone .taxi,
        body #app .phone .delivery,
        body #app .phone .ravito {
          background: #000;
          color: #fff;
        }
        body #app .phone .taxi *,
        body #app .phone .delivery *,
        body #app .phone .ravito *,
        body #app .phone .ravito-ads__filters *,
        body #app .phone .family * {
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
        }
        body #app .phone .taxi .car-number-chars,
        body #app .phone .delivery .car-number-chars,
        body #app .phone .ravito .car-number-chars,
        body #app .phone .ravito-ads__filters .car-number-chars,
        body #app .phone .family .car-number-chars,
        body #app .phone .taxi .car-number-chars span,
        body #app .phone .delivery .car-number-chars span,
        body #app .phone .ravito .car-number-chars span,
        body #app .phone .ravito-ads__filters .car-number-chars span,
        body #app .phone .family .car-number-chars span {
          font-family: "RoadNumbers2\\.0", "Open Sans", sans-serif;
        }
        body #app .phone .taxi .car-number-plate_custom .car-number-chars-1,
        body #app .phone .delivery .car-number-plate_custom .car-number-chars-1,
        body #app .phone .ravito .car-number-plate_custom .car-number-chars-1,
        body #app .phone .ravito-ads__filters .car-number-plate_custom .car-number-chars-1,
        body #app .phone .family .car-number-plate_custom .car-number-chars-1,
        body #app .phone .taxi .car-number-plate_custom .car-number-chars-1 span,
        body #app .phone .delivery .car-number-plate_custom .car-number-chars-1 span,
        body #app .phone .ravito .car-number-plate_custom .car-number-chars-1 span,
        body #app .phone .ravito-ads__filters .car-number-plate_custom .car-number-chars-1 span,
        body #app .phone .family .car-number-plate_custom .car-number-chars-1 span {
          font-family: "232MKSD", "Open Sans", sans-serif;
        }
        body #app .phone .taxi .scrollable-container__rail_y,
        body #app .phone .delivery .scrollable-container__rail_y,
        body #app .phone .ravito .scrollable-container__rail_y,
        body #app .phone .ravito-ads__filters .scrollable-container__rail_y,
        body #app .phone .family .scrollable-container__rail_y {
          right: 0.221vh;
          width: 0.221vh;
          border-radius: 0.11vh;
        }
        body #app .phone .taxi .scrollable-container__rail-background,
        body #app .phone .delivery .scrollable-container__rail-background,
        body #app .phone .ravito .scrollable-container__rail-background,
        body #app .phone .ravito-ads__filters .scrollable-container__rail-background,
        body #app .phone .family .scrollable-container__rail-background {
          background: none;
        }
        body #app .phone .taxi .scrollable-container-thumb,
        body #app .phone .delivery .scrollable-container-thumb,
        body #app .phone .ravito .scrollable-container-thumb,
        body #app .phone .ravito-ads__filters .scrollable-container-thumb,
        body #app .phone .family .scrollable-container-thumb {
          border-radius: 0.11vh;
          background: rgba(235, 235, 245, 0.3);
        }
        body #app .phone .taxi .main-button,
        body #app .phone .delivery .main-button,
        body #app .phone .ravito .main-button,
        body #app .phone .ravito-ads__filters .main-button,
        body #app .phone .family .main-button {
          --shadow-color: rgba(0, 0, 0, 0);
        }
        body #app .phone .taxi .main-button__component,
        body #app .phone .delivery .main-button__component,
        body #app .phone .ravito .main-button__component,
        body #app .phone .ravito-ads__filters .main-button__component,
        body #app .phone .family .main-button__component {
          border-radius: 2.062vh !important;
          box-shadow: none;
          font-size: 1.252vh;
          font-weight: 600;
          letter-spacing: 0;
          text-transform: none;
        }
        body #app .phone .taxi .main-button__shadow,
        body #app .phone .delivery .main-button__shadow,
        body #app .phone .ravito .main-button__shadow,
        body #app .phone .ravito-ads__filters .main-button__shadow,
        body #app .phone .family .main-button__shadow,
        body #app .phone .taxi .main-button .widget-wrapper__borders,
        body #app .phone .delivery .main-button .widget-wrapper__borders,
        body #app .phone .ravito .main-button .widget-wrapper__borders,
        body #app .phone .ravito-ads__filters .main-button .widget-wrapper__borders,
        body #app .phone .family .main-button .widget-wrapper__borders,
        body #app .phone .taxi .main-button .widget-wrapper__light,
        body #app .phone .delivery .main-button .widget-wrapper__light,
        body #app .phone .ravito .main-button .widget-wrapper__light,
        body #app .phone .ravito-ads__filters .main-button .widget-wrapper__light,
        body #app .phone .family .main-button .widget-wrapper__light,
        body #app .phone .taxi .main-button .hover-wrapper__lignt-container,
        body #app .phone .delivery .main-button .hover-wrapper__lignt-container,
        body #app .phone .ravito .main-button .hover-wrapper__lignt-container,
        body #app .phone .ravito-ads__filters .main-button .hover-wrapper__lignt-container,
        body #app .phone .family .main-button .hover-wrapper__lignt-container {
          display: none;
        }
        body #app .phone .taxi .main-button_transparent,
        body #app .phone .delivery .main-button_transparent,
        body #app .phone .ravito .main-button_transparent,
        body #app .phone .ravito-ads__filters .main-button_transparent,
        body #app .phone .family .main-button_transparent,
        body #app .phone .taxi .main-button_transparent_default,
        body #app .phone .delivery .main-button_transparent_default,
        body #app .phone .ravito .main-button_transparent_default,
        body #app .phone .ravito-ads__filters .main-button_transparent_default,
        body #app .phone .family .main-button_transparent_default,
        body #app .phone .taxi .main-button_dark,
        body #app .phone .delivery .main-button_dark,
        body #app .phone .ravito .main-button_dark,
        body #app .phone .ravito-ads__filters .main-button_dark,
        body #app .phone .family .main-button_dark,
        body #app .phone .taxi .main-button_gray,
        body #app .phone .delivery .main-button_gray,
        body #app .phone .ravito .main-button_gray,
        body #app .phone .ravito-ads__filters .main-button_gray,
        body #app .phone .family .main-button_gray {
          --color: #fff;
          --background-color: rgba(118, 118, 128, 0.24);
          --active-background-color: rgba(118, 118, 128, 0.36);
          --active-color: #fff;
          background-color: rgba(0, 0, 0, 0);
        }
        body #app .phone .taxi .main-button_white,
        body #app .phone .delivery .main-button_white,
        body #app .phone .ravito .main-button_white,
        body #app .phone .ravito-ads__filters .main-button_white,
        body #app .phone .family .main-button_white {
          --color: #000;
          --background-color: #fff;
          --active-background-color: rgba(255, 255, 255, 0.7);
          --active-color: #000;
        }
        body #app .phone .taxi .main-button_transparent_red,
        body #app .phone .delivery .main-button_transparent_red,
        body #app .phone .ravito .main-button_transparent_red,
        body #app .phone .ravito-ads__filters .main-button_transparent_red,
        body #app .phone .family .main-button_transparent_red {
          --color: #ff453a;
          --background-color: rgba(255, 69, 58, 0.16);
          --active-background-color: rgba(255, 69, 58, 0.26);
          --active-color: #ff453a;
        }
        body #app .phone .taxi .main-button_red,
        body #app .phone .delivery .main-button_red,
        body #app .phone .ravito .main-button_red,
        body #app .phone .ravito-ads__filters .main-button_red,
        body #app .phone .family .main-button_red {
          --color: #fff;
          --background-color: #ff453a;
          --active-background-color: rgba(255, 69, 58, 0.7);
        }
        body #app .phone .taxi .main-button_green,
        body #app .phone .delivery .main-button_green,
        body #app .phone .ravito .main-button_green,
        body #app .phone .ravito-ads__filters .main-button_green,
        body #app .phone .family .main-button_green,
        body #app .phone .taxi .main-button_light_green,
        body #app .phone .delivery .main-button_light_green,
        body #app .phone .ravito .main-button_light_green,
        body #app .phone .ravito-ads__filters .main-button_light_green,
        body #app .phone .family .main-button_light_green {
          --color: #fff;
          --background-color: #30d158;
          --active-background-color: rgba(48, 209, 88, 0.7);
        }
        body #app .phone .taxi .main-button_blue,
        body #app .phone .delivery .main-button_blue,
        body #app .phone .ravito .main-button_blue,
        body #app .phone .ravito-ads__filters .main-button_blue,
        body #app .phone .family .main-button_blue {
          --color: #fff;
          --background-color: #0a84ff;
          --active-background-color: rgba(10, 132, 255, 0.7);
        }
        body #app .phone .taxi .input-field,
        body #app .phone .delivery .input-field,
        body #app .phone .ravito .input-field,
        body #app .phone .ravito-ads__filters .input-field,
        body #app .phone .family .input-field {
          border-color: rgba(0, 0, 0, 0);
          border-radius: 1.473vh;
          background-color: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .taxi .input-field.hoverable:hover,
        body #app .phone .delivery .input-field.hoverable:hover,
        body #app .phone .ravito .input-field.hoverable:hover,
        body #app .phone .ravito-ads__filters .input-field.hoverable:hover,
        body #app .phone .family .input-field.hoverable:hover,
        body #app .phone .taxi .input-field.focused,
        body #app .phone .delivery .input-field.focused,
        body #app .phone .ravito .input-field.focused,
        body #app .phone .ravito-ads__filters .input-field.focused,
        body #app .phone .family .input-field.focused {
          background-color: rgba(118, 118, 128, 0.32);
        }
        body #app .phone .taxi .input-field.failure,
        body #app .phone .delivery .input-field.failure,
        body #app .phone .ravito .input-field.failure,
        body #app .phone .ravito-ads__filters .input-field.failure,
        body #app .phone .family .input-field.failure {
          background-color: rgba(255, 69, 58, 0.16);
        }
        body #app .phone .taxi .input-field__inner-border,
        body #app .phone .delivery .input-field__inner-border,
        body #app .phone .ravito .input-field__inner-border,
        body #app .phone .ravito-ads__filters .input-field__inner-border,
        body #app .phone .family .input-field__inner-border,
        body #app .phone .taxi .input-field__outer-border,
        body #app .phone .delivery .input-field__outer-border,
        body #app .phone .ravito .input-field__outer-border,
        body #app .phone .ravito-ads__filters .input-field__outer-border,
        body #app .phone .family .input-field__outer-border {
          display: none;
        }
        body #app .phone .taxi .input-field input,
        body #app .phone .delivery .input-field input,
        body #app .phone .ravito .input-field input,
        body #app .phone .ravito-ads__filters .input-field input,
        body #app .phone .family .input-field input {
          color: #fff;
          font-weight: 400;
        }
        body #app .phone .taxi .input-field__placeholder,
        body #app .phone .delivery .input-field__placeholder,
        body #app .phone .ravito .input-field__placeholder,
        body #app .phone .ravito-ads__filters .input-field__placeholder,
        body #app .phone .family .input-field__placeholder {
          color: rgba(235, 235, 245, 0.3);
          font-weight: 400;
        }
        body #app .phone .taxi .btn-with-tooltip,
        body #app .phone .delivery .btn-with-tooltip,
        body #app .phone .ravito .btn-with-tooltip,
        body #app .phone .ravito-ads__filters .btn-with-tooltip,
        body #app .phone .family .btn-with-tooltip {
          border-color: rgba(235, 235, 245, 0.3);
        }
        body #app .phone .taxi .btn-with-tooltip__borders,
        body #app .phone .delivery .btn-with-tooltip__borders,
        body #app .phone .ravito .btn-with-tooltip__borders,
        body #app .phone .ravito-ads__filters .btn-with-tooltip__borders,
        body #app .phone .family .btn-with-tooltip__borders {
          display: none;
        }
        body #app .phone .taxi .tooltip,
        body #app .phone .delivery .tooltip,
        body #app .phone .ravito .tooltip,
        body #app .phone .ravito-ads__filters .tooltip,
        body #app .phone .family .tooltip {
          border-radius: 0.884vh;
          background: #2c2c2e;
          box-shadow: 0 0.295vh 1.179vh rgba(0, 0, 0, 0.4);
          color: #fff;
        }
        body #app .phone .taxi .tooltip__triangle,
        body #app .phone .delivery .tooltip__triangle,
        body #app .phone .ravito .tooltip__triangle,
        body #app .phone .ravito-ads__filters .tooltip__triangle,
        body #app .phone .family .tooltip__triangle {
          border-bottom-color: #2c2c2e;
          filter: none;
        }
        body #app .phone .taxi-client-page,
        body #app .phone .taxi-client-page__profile {
          background: #000;
        }
        body #app .phone .taxi-client-page__destination-content {
          background: none;
        }
        body #app .phone .taxi-client-page__map {
          border-radius: 2.21vh;
        }
        body #app .phone .taxi-driver-page,
        body #app .phone .taxi-orders-list,
        body #app .phone .taxi-history {
          padding-bottom: 6.187vh;
        }
        body #app .phone .taxi-modal_nav-space {
          padding-bottom: 6.187vh;
        }
        body #app .phone .taxi-tabs {
          left: 8.912vh;
          bottom: 0.589vh;
          width: 11.785vh;
          height: 4.567vh;
          border-radius: 2.283vh;
          background: rgba(44, 44, 46, 0.94);
          box-shadow: 0 0.589vh 2.062vh rgba(0, 0, 0, 0.5), inset 0 0 0 0.074vh rgba(255, 255, 255, 0.09);
        }
        body #app .phone .taxi-tabs__tab {
          width: 5.303vh;
          height: 3.977vh;
          border-radius: 1.989vh;
          opacity: 0.55;
          transition: opacity 0.25s ease, background-color 0.25s ease;
        }
        body #app .phone .taxi-tabs__tab + .taxi-tabs__tab {
          margin-left: 0.295vh;
        }
        body #app .phone .taxi-tabs__tab:hover {
          opacity: 1;
        }
        body #app .phone .taxi-tabs__tab_active {
          background-color: rgba(255, 255, 255, 0.14);
          opacity: 1;
        }
        body #app .phone .taxi-tabs__tab-icon {
          width: 2.062vh;
          height: 2.062vh;
        }
        body #app .phone .taxi-profile-card__avatar {
          border-color: rgba(0, 0, 0, 0);
          background: #2c2c2e;
        }
        body #app .phone .taxi .taxi-profile-card__name {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .taxi .taxi-profile-card__rating-value {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .taxi .modal {
          background: rgba(0, 0, 0, 0.5);
        }
        body #app .phone .taxi .modal_without-backdrop {
          background: none;
        }
        body #app .phone .taxi .modal__content {
          border: none;
          border-radius: 2.504vh;
          background: #1c1c1e;
          box-shadow: 0 0.737vh 2.946vh rgba(0, 0, 0, 0.5), inset 0 0 0 0.074vh rgba(255, 255, 255, 0.08);
        }
        body #app .phone .taxi .modal_bottom .modal__content {
          border-radius: 2.799vh 2.799vh 0 0;
          box-shadow: 0 -0.442vh 2.21vh rgba(0, 0, 0, 0.35), inset 0 0.074vh 0 rgba(255, 255, 255, 0.1);
        }
        body #app .phone .taxi-status-strip {
          margin-bottom: -2.799vh;
          padding: 0.81vh 1.768vh 3.609vh;
          border-radius: 2.799vh 2.799vh 0 0;
          color: #000;
          font-size: 1.105vh;
          font-weight: 600;
          letter-spacing: 0.015vh;
          line-height: 1.473vh;
          text-transform: none;
        }
        body #app .phone .taxi-status-strip_warning {
          background: #ff9f0a;
        }
        body #app .phone .taxi-address-card,
        body #app .phone .taxi-payment-card {
          border-radius: 1.473vh;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .taxi-address-card__text-content {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .taxi-separator__line {
          display: none;
        }
        body #app .phone .taxi-separator__text {
          padding-left: 1.179vh;
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 600;
          letter-spacing: 0.015vh;
          text-transform: none;
        }
        body #app .phone .destination-fields__input-value-text {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 500;
        }
        body #app .phone .destination-fields__input .input-field__placeholder,
        body #app .phone .destination-fields__input input {
          font-size: 1.252vh;
        }
        body #app .phone .taxi .input-field.focused {
          box-shadow: inset 0 0 0 0.11vh #ffb110;
        }
        body #app .phone .destination-recommendations {
          border: none;
          border-radius: 1.473vh;
          background: rgba(118, 118, 128, 0.24);
        }
        body #app .phone .destination-recommendations__title {
          padding: 0 1.179vh;
          background: none;
          color: rgba(235, 235, 245, 0.6);
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.022vh;
          text-transform: none;
        }
        body #app .phone .destination-recommendations__item {
          border-top: 0.09vh solid rgba(84, 84, 88, 0.6);
          transition: background-color 0.2s ease;
        }
        body #app .phone .destination-recommendations__item:hover {
          background: rgba(118, 118, 128, 0.2);
        }
        body #app .phone .destination-recommendations__text {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .destination-modal__location-text {
          color: #fff;
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .destination-modal__location .main-button__text {
          font-size: 1.252vh;
          font-weight: 500;
        }
        body #app .phone .destination-modal__price-skeleton {
          border-radius: 1.473vh;
        }
        body #app .phone .destination-modal__free-description {
          border-radius: 1.179vh;
          background: rgba(10, 132, 255, 0.16);
          color: #6cb6ff;
          font-size: 0.958vh;
          font-weight: 500;
        }
        body #app .phone .taxi-payment-card__title-text {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .taxi-payment-card__value-text {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .taxi-payment-card__value-text_unavailable {
          color: rgba(235, 235, 245, 0.3);
        }
        body #app .phone .taxi-payment-card__divider {
          box-sizing: border-box;
          border-top: 0.09vh solid rgba(84, 84, 88, 0.6);
          background: none;
        }
        body #app .phone .ride-actions__order-text,
        body #app .phone .ride-actions__order-value {
          color: #000;
          font-size: 1.252vh;
          font-weight: 600;
          text-transform: none;
        }
        body #app .phone .not-found-state__text,
        body #app .phone .taxi-driver-page-status__text,
        body #app .phone .taxi-orders-list__search-text,
        body #app .phone .taxi-orders-list__status-text,
        body #app .phone .taxi-orders-list__blocked-text {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .taxi-driver-card__avatar,
        body #app .phone .taxi-trip__avatar,
        body #app .phone .end-trip__avatar,
        body #app .phone .client-end-trip__avatar {
          border: 0.074vh solid rgba(255, 255, 255, 0.12);
          background: #2c2c2e;
          box-shadow: 0 0.442vh 1.473vh rgba(0, 0, 0, 0.45);
          filter: none;
        }
        body #app .phone .taxi-driver-card__username,
        body #app .phone .taxi-trip__username,
        body #app .phone .end-trip__username {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .end-trip__username_delivery {
          color: #ff9f0a;
        }
        body #app .phone .taxi-driver-card__info {
          color: #fff;
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.022vh;
        }
        body #app .phone .taxi-driver-card__info-car-brand,
        body #app .phone .taxi-driver-card__info-car-number {
          padding-left: 0.81vh;
          padding-right: 0.81vh;
          border-radius: 1.252vh;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .taxi-driver-card__info-car-number-dot {
          background: rgba(235, 235, 245, 0.3);
        }
        body #app .phone .taxi-rating-badge,
        body #app .phone .taxi-trip__status,
        body #app .phone .end-trip__status,
        body #app .phone .end-trip__rating {
          padding-left: 0.81vh;
          padding-right: 0.81vh;
          border-radius: 1.326vh;
          box-shadow: none;
        }
        body #app .phone .taxi-rating-badge_star {
          background: rgba(255, 177, 16, 0.16);
        }
        body #app .phone .taxi-rating-badge_heart,
        body #app .phone .end-trip__rating {
          background: rgba(255, 69, 58, 0.16);
        }
        body #app .phone .taxi-rating-badge__text,
        body #app .phone .taxi-trip__status__text,
        body #app .phone .end-trip__status__text,
        body #app .phone .end-trip__rating__text {
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.022vh;
          text-transform: none;
        }
        body #app .phone .taxi-driver-card__waiting-text,
        body #app .phone .taxi-trip__timer__text {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
        }
        body #app .phone .taxi-trip-screen__overlay,
        body #app .phone .end-trip-screen__overlay,
        body #app .phone .client-end-trip-screen__overlay {
          background: rgba(0, 0, 0, 0.6);
        }
        body #app .phone .taxi-trip,
        body #app .phone .end-trip,
        body #app .phone .client-end-trip {
          border-radius: 2.799vh 2.799vh 0 0;
          background: #1c1c1e;
          box-shadow: inset 0 0.074vh 0 rgba(255, 255, 255, 0.1);
        }
        body #app .phone .taxi-trip__address,
        body #app .phone .taxi-trip__price,
        body #app .phone .end-trip__summary {
          border-radius: 1.473vh;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .taxi-trip__address__road__item__text {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .taxi-trip__address__route__item__text {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 500;
        }
        body #app .phone .taxi-trip__price__value {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .end-trip__summary__label {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .end-trip__summary__label_tips {
          color: #ffb110;
        }
        body #app .phone .end-trip__summary__amount {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .end-trip__summary__percent {
          color: rgba(235, 235, 245, 0.6);
        }
        body #app .phone .end-trip__reward__title {
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.022vh;
          text-shadow: none;
          text-transform: none;
        }
        body #app .phone .end-trip__reward__card {
          border-radius: 1.473vh;
          background: rgba(255, 177, 16, 0.14);
          box-shadow: none;
        }
        body #app .phone .end-trip__reward__card__value {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .client-end-trip__title {
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .client-end-trip__rating__header__deco,
        body #app .phone .client-end-trip__tips__header__deco {
          background-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .client-end-trip__rating__header__title,
        body #app .phone .client-end-trip__tips__header__title {
          color: rgba(235, 235, 245, 0.6);
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.044vh;
        }
        body #app .phone .amount-presets__item {
          border-color: rgba(0, 0, 0, 0);
          border-radius: 1.473vh;
          background: rgba(118, 118, 128, 0.24);
        }
        body #app .phone .amount-presets__item_active {
          border-color: #ffb110;
          background: rgba(255, 177, 16, 0.18);
        }
        body #app .phone .amount-presets__value {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 600;
        }
        body #app .phone .amount-range-input {
          border-color: rgba(0, 0, 0, 0);
          border-radius: 1.473vh;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .amount-range-input_focused {
          border-color: #ffb110;
          box-shadow: none;
        }
        body #app .phone .amount-range-input__track,
        body #app .phone .amount-range-input__slider {
          left: 1.326vh;
          right: 1.326vh;
        }
        body #app .phone .amount-range-input__track {
          border-radius: 0;
        }
        body #app .phone .amount-range-input__slider .knob {
          border-color: #ffb110;
          border-radius: 50%;
          background: #ffb110 !important;
          box-shadow: 0 0.074vh 0.295vh rgba(0, 0, 0, 0.4);
        }
        body #app .phone .amount-range-input__field {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 500;
        }
        body #app .phone .amount-range-input__placeholder {
          color: rgba(235, 235, 245, 0.3);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .activity-block {
          border-radius: 1.473vh;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .activity-block__fill {
          border-radius: 1.473vh 0 0 1.473vh;
          background: rgba(100, 210, 255, 0.3);
        }
        body #app .phone .activity-block__fill_edge {
          border-radius: 1.473vh;
        }
        body #app .phone .activity-block__fill-border {
          background: #64d2ff;
        }
        body #app .phone .activity-block__label {
          color: #fff;
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.044vh;
        }
        body #app .phone .activity-block__counter {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .activity-block__counter-current {
          color: #64d2ff;
        }
        body #app .phone .taxi-driver-page-level {
          border-radius: 1.473vh;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .taxi-driver-page-level::before {
          display: none;
        }
        body #app .phone .taxi-driver-page-level_max {
          background: rgba(94, 92, 230, 0.22);
        }
        body #app .phone .taxi-driver-page-level__badge {
          font-size: 1.105vh;
          font-weight: 700;
        }
        body #app .phone .taxi-driver-page-level__badge-info {
          color: #fff;
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.044vh;
        }
        body #app .phone .taxi-driver-page-level__exp-info {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .taxi-driver-page-date {
          border-radius: 1.473vh 1.473vh 0 0;
          background: rgba(118, 118, 128, 0.36);
          box-shadow: none;
        }
        body #app .phone .taxi-driver-page-date__value-content {
          color: #fff;
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.044vh;
        }
        body #app .phone .taxi-driver-page-stat-rows {
          border-radius: 0 0 1.473vh 1.473vh;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .taxi-driver-page-stat-rows__hr {
          background: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .taxi-driver-page-stat-row__label {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .taxi-driver-page-stat-row__value {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .taxi-driver-page-stat-row_income .taxi-driver-page-stat-row__label {
          color: #30d158;
        }
        body #app .phone .taxi-driver-page-stat-row_exp .taxi-driver-page-stat-row__label {
          color: #8e8cff;
        }
        body #app .phone .taxi-orders-list__orders,
        body #app .phone .taxi-history__orders {
          background: none;
        }
        body #app .phone .taxi-orders-list__separation {
          background: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .taxi-order-card {
          border-radius: 1.768vh;
          background-color: #1c1c1e;
          box-shadow: none;
        }
        body #app .phone .taxi-order-card_active {
          background-color: #2c2c2e;
          box-shadow: none;
        }
        body #app .phone .taxi-order-card__header-icon {
          border-color: rgba(0, 0, 0, 0);
          background-color: rgba(118, 118, 128, 0.24);
        }
        body #app .phone .taxi-order-card__header-name {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .taxi-order-card_delivery .taxi-order-card__header-name {
          color: #ff9f0a;
        }
        body #app .phone .taxi-order-card__header-description {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .taxi-order-card__content-location,
        body #app .phone .taxi-order-card__content-price {
          border-radius: 1.179vh;
          background-color: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .taxi-order-card__content-description {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
        }
        body #app .phone .taxi-order-card__price-title {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .taxi-order-card__price-value {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .taxi-order-card__reward-container {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .taxi-order-card__location-text {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 500;
        }
        body #app .phone .taxi-order-card__bet-container {
          color: rgba(235, 235, 245, 0.6);
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.044vh;
        }
        body #app .phone .taxi-order-card__bet-line {
          background-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .taxi-order-card__footer {
          border-radius: 1.031vh;
          background-color: rgba(48, 209, 88, 0.3);
          box-shadow: none;
          color: #fff;
          font-size: 0.884vh;
          font-weight: 600;
          letter-spacing: 0.037vh;
        }
        body #app .phone .taxi-order-card_client-cancel .taxi-order-card__footer {
          background-color: rgba(255, 159, 10, 0.3);
        }
        body #app .phone .taxi-order-card_driver-cancel .taxi-order-card__footer {
          background-color: rgba(255, 69, 58, 0.3);
        }
        body #app .phone .taxi-order-card_done .taxi-order-card__reward-container,
        body #app .phone .taxi-order-card_client-cancel .taxi-order-card__reward-container {
          border-radius: 1.179vh;
          background-color: rgba(255, 177, 16, 0.14);
          box-shadow: none;
        }
        body #app .phone .taxi-orders-list__advice {
          border-radius: 1.473vh;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .taxi-orders-list__advice-line {
          display: none;
        }
        body #app .phone .taxi-orders-list__advice-title {
          color: #fff;
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.044vh;
        }
        body #app .phone .taxi-orders-list__advice-text {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
        }
        body #app .phone .taxi-history__empty-title {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .taxi-history__empty-description {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
        }
        body #app .phone .taxi-cancel-modal {
          border-radius: 0;
          background: none;
        }
        body #app .phone .taxi-cancel-modal__header {
          justify-content: center;
          box-shadow: none;
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
          letter-spacing: 0.037vh;
        }
        body #app .phone .taxi-cancel-modal__content {
          padding-top: 0;
        }
        body #app .phone .taxi-cancel-modal__content-description {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
          line-height: 1.473vh;
          text-align: center;
        }
        body #app .phone .taxi-cancel-modal__info {
          border-radius: 1.031vh;
          box-shadow: none;
        }
        body #app .phone .taxi-cancel-modal__info_red {
          background-color: rgba(255, 69, 58, 0.16);
        }
        body #app .phone .taxi-cancel-modal__info_yellow {
          background-color: rgba(255, 177, 16, 0.16);
        }
        body #app .phone .taxi-cancel-modal__info-line_top {
          display: none;
        }
        body #app .phone .taxi-cancel-modal__info-title {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
        }
        body #app .phone .taxi-cancel-modal__info_yellow .taxi-cancel-modal__info-text {
          color: #ffd27a;
        }
        body #app .phone .taxi-cancel-modal__info-number {
          color: #fff;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .taxi-cancel-modal__info-minus {
          color: #ff453a;
        }
        body #app .phone .delivery,
        body #app .phone .delivery-head,
        body #app .phone .delivery-head_gray,
        body #app .phone .delivery-main,
        body #app .phone .searching-finishing,
        body #app .phone .searching-finishing__status {
          background: none;
        }
        body #app .phone .delivery-logo {
          background: #000;
        }
        body #app .phone .delivery .main-button__component {
          font-size: 1.105vh;
          letter-spacing: 0.044vh;
          text-transform: uppercase;
        }
        body #app .phone .delivery .main-button_orange {
          --color: #fff;
          --background-color: #ff6d00;
          --active-background-color: rgba(255, 109, 0, 0.7);
          --active-color: #fff;
        }
        body #app .phone .delivery-head__title {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 700;
        }
        body #app .phone .delivery-head .work {
          border-radius: 50% !important;
          background: rgba(118, 118, 128, 0.32);
          box-shadow: none;
        }
        body #app .phone .delivery-head .work .widget-wrapper__borders,
        body #app .phone .delivery-head .work .widget-wrapper__light {
          display: none;
        }
        body #app .phone .delivery-catalog__full-price-title,
        body #app .phone .delivery-orders__full-price-title,
        body #app .phone .delivery-payment__full-price-title,
        body #app .phone .searching-finishing__tips-title,
        body #app .phone .warehouse-choose__choose-title {
          color: rgba(235, 235, 245, 0.6);
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.044vh;
        }
        body #app .phone .delivery-catalog__full-price-title div,
        body #app .phone .delivery-orders__full-price-title div,
        body #app .phone .searching-finishing__tips-title div,
        body #app .phone .warehouse-choose__choose-title div {
          background-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .delivery-payment__full-price_line-separation {
          border-bottom-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .delivery-worker__description,
        body #app .phone .delivery-orders__description,
        body #app .phone .delivery-payment__description,
        body #app .phone .searching-finishing__description {
          border-radius: 1.179vh;
          background-color: rgba(10, 132, 255, 0.16);
          color: #6cb6ff;
          font-size: 1.031vh;
          font-weight: 500;
        }
        body #app .phone .delivery-catalog__cards .card-data {
          border-radius: 1.768vh;
          background: #1c1c1e;
        }
        body #app .phone .delivery-catalog__cards .card_active .card-data {
          background-color: rgba(255, 109, 0, 0.22);
        }
        body #app .phone .delivery_with-hover .delivery-catalog__cards .card:hover .card-data {
          background-color: #2c2c2e;
        }
        body #app .phone .delivery_with-hover .delivery-catalog__cards .card_active:hover .card-data {
          background-color: rgba(255, 109, 0, 0.3);
        }
        body #app .phone .delivery-catalog__cards .card-data--title,
        body #app .phone .card-cart__data--title {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .delivery-catalog__cards .card-data__info {
          border-radius: 0 0 1.768vh 1.768vh;
          background-color: rgba(118, 118, 128, 0.18);
        }
        body #app .phone .delivery-catalog__cards .card-data--price,
        body #app .phone .card-cart__data--price {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .delivery .card-buy,
        body #app .phone .delivery .card-remove {
          border-radius: 50% !important;
          background: rgba(118, 118, 128, 0.32);
          box-shadow: none;
        }
        body #app .phone .delivery .card-buy .widget-wrapper__borders,
        body #app .phone .delivery .card-buy .widget-wrapper__light,
        body #app .phone .delivery .card-remove .widget-wrapper__borders,
        body #app .phone .delivery .card-remove .widget-wrapper__light {
          display: none;
        }
        body #app .phone .delivery-catalog__controls,
        body #app .phone .delivery-catalog__controls-mask {
          background-color: #000;
        }
        body #app .phone .delivery-catalog__full-price-wrap,
        body #app .phone .delivery-orders__full-price-wrap {
          border-radius: 1.473vh;
          background-color: rgba(118, 118, 128, 0.24);
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .card-cart {
          border-radius: 1.768vh;
          background-color: #1c1c1e;
        }
        body #app .phone .card-cart__data--weight {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .delivery-ways__item {
          border-radius: 1.473vh !important;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .delivery-ways__item .widget-wrapper__borders,
        body #app .phone .delivery-ways__item .widget-wrapper__light {
          display: none;
        }
        body #app .phone .delivery-ways__item.active {
          background-color: rgba(255, 109, 0, 0.2);
          box-shadow: inset 0 0 0 0.11vh #ff6d00;
        }
        body #app .phone .delivery-ways__item .wrap {
          color: #fff;
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .delivery-payment__list {
          border-radius: 1.473vh;
          background: #1c1c1e;
        }
        body #app .phone .delivery-searching {
          background-image: none;
        }
        body #app .phone .delivery-searching span {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .searching-finishing__info {
          border-radius: 2.799vh 2.799vh 0 0;
          background-color: #1c1c1e;
          box-shadow: inset 0 0.074vh 0 rgba(255, 255, 255, 0.1);
        }
        body #app .phone .searching-finishing__title {
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .searching-finishing__avatar {
          background-color: #2c2c2e;
          box-shadow: 0 0 0 0.074vh rgba(255, 255, 255, 0.12);
        }
        body #app .phone .searching-finishing__name,
        body #app .phone .warehouse-waiting__name {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .searching-finishing__prepairing,
        body #app .phone .warehouse-waiting__description {
          padding-left: 0.81vh;
          padding-right: 0.81vh;
          border-radius: 0.884vh;
          background-color: rgba(118, 118, 128, 0.24);
          color: #fff;
          font-size: 0.884vh;
          font-weight: 600;
          letter-spacing: 0.037vh;
        }
        body #app .phone .searching-finishing__tips-button {
          border-radius: 1.179vh !important;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .searching-finishing__tips-button .widget-wrapper__borders,
        body #app .phone .searching-finishing__tips-button .widget-wrapper__light {
          display: none;
        }
        body #app .phone .searching-finishing__tips-button_active {
          background-color: rgba(255, 109, 0, 0.22);
          box-shadow: inset 0 0 0 0.11vh #ff6d00;
        }
        body #app .phone .searching-finishing__tips-button-wrapper {
          color: #fff;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .delivery-worker .delivery-catalog__item {
          border-radius: 1.768vh;
          background-color: #1c1c1e;
        }
        body #app .phone .delivery_with-hover .delivery-worker .delivery-catalog__item:hover {
          background: #2c2c2e;
        }
        body #app .phone .delivery-worker .delivery-catalog__item-title,
        body #app .phone .warehouse-choose-order__title {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .delivery-worker .delivery-catalog__item-geo span,
        body #app .phone .warehouse-choose-order__geo span,
        body #app .phone .warehouse-choose-order__weight span,
        body #app .phone .warehouse-choose-card__geo {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .delivery-worker .delivery-catalog__item-income {
          border-radius: 0 0 1.768vh 1.768vh;
          background-color: rgba(118, 118, 128, 0.18);
        }
        body #app .phone .warehouse-choose-order__income,
        body #app .phone .warehouse-waiting__price,
        body #app .phone .warehouse-waiting__timer-wrap {
          border-radius: 1.473vh;
          background-color: rgba(118, 118, 128, 0.24);
        }
        body #app .phone .delivery-worker .delivery-catalog__item-count span,
        body #app .phone .warehouse-choose-order__count span,
        body #app .phone .warehouse-waiting__price {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .delivery-worker .delivery-catalog__item-description,
        body #app .phone .warehouse-choose-order__description,
        body #app .phone .warehouse-choose-card__description,
        body #app .phone .warehouse-waiting__timer-wrap {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .warehouse-choose-card {
          border-radius: 1.768vh !important;
          background: #1c1c1e;
          box-shadow: none;
        }
        body #app .phone .warehouse-choose-card .widget-wrapper__borders,
        body #app .phone .warehouse-choose-card .widget-wrapper__light {
          display: none;
        }
        body #app .phone .warehouse-choose-card_active {
          background-color: rgba(255, 109, 0, 0.2);
          box-shadow: inset 0 0 0 0.11vh #ff6d00;
        }
        body #app .phone .warehouse-choose-card__header {
          background-color: rgba(118, 118, 128, 0.18);
          color: #fff;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .warehouse-choose-card__money {
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .warehouse-choose-card__price {
          color: #fff;
        }
        body #app .phone .warehouse-choose-card__benefit {
          border-radius: 0.737vh;
          background-color: rgba(48, 209, 88, 0.2);
        }
        body #app .phone .warehouse-choose-card__benefit span {
          color: #30d158;
          font-size: 0.884vh;
          font-weight: 600;
          letter-spacing: 0.029vh;
        }
        body #app .phone .carsharing * {
          font-family: "SF Pro Display", "Inter", "Open Sans", sans-serif;
          font-style: normal;
        }
        body #app .phone .carsharing .scrollable-container__rail_y {
          right: 0.221vh;
          width: 0.221vh;
          border-radius: 0.11vh;
        }
        body #app .phone .carsharing .scrollable-container__rail-background {
          background: none;
        }
        body #app .phone .carsharing .scrollable-container-thumb {
          border-radius: 0.11vh;
          background: rgba(60, 60, 67, 0.3);
        }
        body #app .phone .carsharing .main-button {
          --shadow-color: rgba(0, 0, 0, 0);
        }
        body #app .phone .carsharing .main-button__component {
          border-radius: 2.062vh !important;
          box-shadow: none;
          font-size: 1.252vh;
          font-weight: 600;
          letter-spacing: 0;
          text-transform: none;
        }
        body #app .phone .carsharing .main-button__shadow,
        body #app .phone .carsharing .main-button .widget-wrapper__borders,
        body #app .phone .carsharing .main-button .widget-wrapper__light,
        body #app .phone .carsharing .main-button .hover-wrapper__lignt-container {
          display: none;
        }
        body #app .phone .carsharing .main-button_blue {
          --color: #fff;
          --background-color: #0075de;
          --active-background-color: rgba(0, 117, 222, 0.7);
        }
        body #app .phone .carsharing .main-button_black {
          --color: #fff;
          --background-color: #000;
          --active-background-color: rgba(0, 0, 0, 0.7);
        }
        body #app .phone .car-rent-payment__button {
          border-radius: 2.062vh;
        }
        body #app .phone .carsharing .search {
          background: linear-gradient(180deg, #0075de 0%, #0075de 50%, #f2f2f7 50%, #f2f2f7 100%);
        }
        body #app .phone .carsharing .search__main {
          height: 91%;
          border-radius: 2.21vh 2.21vh 0 0;
          background-color: #f2f2f7;
        }
        body #app .phone .carsharing__loader {
          border-radius: 2.21vh 2.21vh 0 0;
        }
        body #app .phone .carsharing .search__main .empty__list .list__title {
          color: rgba(60, 60, 67, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .carsharing .search__carousel .carousel__item {
          height: 2.21vh;
          border-radius: 1.105vh !important;
          background-color: #fff;
          box-shadow: none;
          color: #000;
          font-size: 1.031vh;
          font-weight: 600;
        }
        body #app .phone .carsharing .search__carousel .carousel__item .widget-wrapper__borders {
          display: none;
        }
        body #app .phone .carsharing .search__carousel .carousel__item--active {
          background-color: #0075de;
          color: #fff;
        }
        body #app .phone .carsharing .card {
          border-radius: 1.768vh;
        }
        body #app .phone .carsharing .card__unavailable {
          border-radius: 1.768vh;
        }
        body #app .phone .carsharing .card__near {
          border-radius: 1.768vh 1.768vh 0 0;
          background-color: #0075de;
        }
        body #app .phone .carsharing .card__near_not {
          background-color: #fff;
        }
        body #app .phone .carsharing .card__near span {
          font-size: 0.884vh;
          font-weight: 600;
          letter-spacing: 0.037vh;
        }
        body #app .phone .carsharing .card__title {
          color: #000;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .carsharing .card__name {
          border-bottom-color: rgba(60, 60, 67, 0.12);
        }
        body #app .phone .carsharing .card__distance {
          color: rgba(60, 60, 67, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .carsharing .card__info .info__item {
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .carsharing .cost__rent--numeric {
          color: #000;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .carsharing .card__service-badge {
          border-radius: 1.031vh;
          background: #ff383c;
        }
        body #app .phone .carsharing .card__service-badge-text {
          color: #fff;
          font-size: 0.958vh;
          font-weight: 600;
          text-transform: none;
        }
        body #app .phone .carsharing .car-rent-info__model--name {
          font-weight: 700;
        }
        body #app .phone .carsharing .car-rent-info__cost {
          border-radius: 2.21vh 2.21vh 0 0;
          background-color: rgba(255, 255, 255, 0.16);
        }
        body #app .phone .carsharing .car-rent-info__cost--text {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .carsharing .car-rent-main {
          border-radius: 2.21vh;
          background: #f2f2f7;
        }
        body #app .phone .carsharing .car-rent-main__map,
        body #app .phone .carsharing .car-rent-main__map #map,
        body #app .phone .carsharing .car-rent-main__distance {
          border-radius: 1.473vh;
        }
        body #app .phone .carsharing .car-rent-main__distance-text {
          color: #fff;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .carsharing .car-rent-main__btn {
          border-radius: 1.841vh !important;
          background: #fff;
          box-shadow: none;
        }
        body #app .phone .carsharing .car-rent-main__btn .widget-wrapper__borders,
        body #app .phone .carsharing .car-rent-main__btn .widget-wrapper__light {
          display: none;
        }
        body #app .phone .carsharing .car-rent-main__btn-text {
          color: #000;
          font-size: 1.252vh;
          font-weight: 600;
          text-transform: none;
        }
        body #app .phone .carsharing .car-rent-specs__title,
        body #app .phone .carsharing .car-rent-main-info__title {
          padding-left: 0.295vh;
          color: rgba(60, 60, 67, 0.6);
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.015vh;
          text-transform: none;
        }
        body #app .phone .carsharing .car-rent-specs__item {
          border-radius: 1.179vh;
          background: #fff;
        }
        body #app .phone .carsharing .car-rent-specs__item-title {
          color: rgba(60, 60, 67, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .carsharing .car-rent-specs__spec-value,
        body #app .phone .carsharing .car-rent-specs__spec-value--fuel,
        body #app .phone .carsharing .car-rent-specs__spec-value--max {
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .carsharing .car-rent-specs__progress,
        body #app .phone .carsharing .car-rent-specs__progress--fuel {
          border-radius: 0.589vh;
          background-color: rgba(120, 120, 128, 0.16);
        }
        body #app .phone .carsharing .car-rent-specs__progress-line {
          background: #3a3a3c;
        }
        body #app .phone .carsharing .car-rent-specs__spec-vehicle--title {
          color: #000;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .carsharing .car-rent-specs__vehicle-id {
          color: #000;
          font-weight: 700;
        }
        body #app .phone .carsharing .car-rent-main-info__banner {
          border-radius: 1.179vh;
          background: #fff;
        }
        body #app .phone .carsharing .car-rent-main-info__text,
        body #app .phone .carsharing .car-rent-main-info__unit {
          color: #000;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .carsharing .tech {
          background: linear-gradient(180deg, #0075de 0%, #0075de 10.3vh, #f2f2f7 10.3vh, #f2f2f7 100%);
        }
        body #app .phone .carsharing .tech__header .header__logo,
        body #app .phone .carsharing .tech__header .header__button {
          border-radius: 1.62vh;
          background: rgba(255, 255, 255, 0.2);
        }
        body #app .phone .carsharing .tech__header .header__button--text {
          color: #fff;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .ravito *,
        body #app .phone .ravito-ads__filters * {
          text-transform: none;
        }
        body #app .phone .ravito {
          background-color: #000;
        }
        body #app .phone .ravito-head {
          border-bottom-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .ravito .ravito-search,
        body #app .phone .ravito .ravito-filters-button {
          border-radius: 1.326vh !important;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .ravito .ravito-search .widget-wrapper__borders,
        body #app .phone .ravito .ravito-search .widget-wrapper__light,
        body #app .phone .ravito .ravito-filters-button .widget-wrapper__borders,
        body #app .phone .ravito .ravito-filters-button .widget-wrapper__light {
          display: none;
        }
        body #app .phone .ravito .ravito-filters-button {
          border-radius: 50% !important;
        }
        body #app .phone .ravito-search__wrap input,
        body #app .phone .ravito-search__wrap-placeholder {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .ravito-head__link {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.473vh;
          font-weight: 600;
          transition: color 0.2s ease;
        }
        body #app .phone .ravito-head__link:hover {
          color: #fff;
        }
        body #app .phone .ravito-ads-adjustments__title {
          color: #fff;
          font-size: 2.062vh;
          font-weight: 700;
          letter-spacing: 0.022vh;
        }
        body #app .phone .ravito-ads-adjustments__sort,
        body #app .phone .ravito-ads-adjustments__sort-title {
          color: rgba(235, 235, 245, 0.3);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .ravito-sort-button__text {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ads-adjustments__tag-wrap span {
          color: #fff;
          font-size: 0.958vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ads__title {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .ravito-ads__pagination {
          border-top-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .ravito-empty {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.473vh;
          font-weight: 500;
        }
        body #app .phone .ravito-ads-card {
          border-radius: 1.62vh;
          background-color: #1c1c1e;
          transition: background-color 0.2s ease;
        }
        body #app .phone .ravito-ads-card:hover {
          background-color: #2c2c2e;
        }
        body #app .phone .ravito-ads-card__image {
          border-radius: 1.62vh 1.62vh 0 0;
        }
        body #app .phone .ravito-ads-card__name {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .ravito-ads-card__cost {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .ravito-ads-card__likes,
        body #app .phone .ravito-ads-card__views {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ads-card__favourite {
          background: rgba(0, 0, 0, 0.45);
        }
        body #app .phone .ravito-ads-card_top {
          background-color: rgba(255, 177, 16, 0.16);
        }
        body #app .phone .ravito-ads-card_top:hover {
          background-color: rgba(255, 177, 16, 0.26);
        }
        body #app .phone .ravito-ads-card_top .ravito-ads-card__name {
          color: #ffb110;
        }
        body #app .phone .ravito-ads-cards__pagination {
          background: rgba(28, 28, 30, 0.92);
        }
        body #app .phone .ravito-pagination__button {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .ravito-pagination__button:hover {
          color: #fff;
        }
        body #app .phone .ravito-pagination__button-icon {
          border: none;
          background-color: rgba(118, 118, 128, 0.24);
        }
        body #app .phone .ravito .ravito-pagination__dots,
        body #app .phone .ravito .ravito-pagination__page-button {
          border-radius: 50% !important;
          box-shadow: none;
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .ravito .ravito-pagination__page-button {
          background: rgba(118, 118, 128, 0.24) !important;
        }
        body #app .phone .ravito .ravito-pagination__page-button .widget-wrapper__borders,
        body #app .phone .ravito .ravito-pagination__page-button .widget-wrapper__light {
          display: none;
        }
        body #app .phone .ravito .ravito-pagination__page-button_active {
          background: #ffb110 !important;
          color: #000;
        }
        body #app .phone .ravito-filters-panel {
          background: #1c1c1e;
        }
        body #app .phone .ravito-filters__header {
          border-bottom-color: rgba(84, 84, 88, 0.6);
          color: #fff;
          font-size: 2.062vh;
          font-weight: 700;
        }
        body #app .phone .ravito-filters__block {
          color: #fff;
        }
        body #app .phone .ravito-filters__block-header_titles-title {
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .ravito-filters__block-header_titles-subtitle {
          font-size: 0.958vh;
          font-weight: 400;
        }
        body #app .phone .ravito-filters-categories__item {
          border-radius: 1.031vh !important;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
          color: #fff;
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .ravito-filters-categories__item .widget-wrapper__borders,
        body #app .phone .ravito-filters-categories__item .widget-wrapper__light {
          display: none;
        }
        body #app .phone .ravito-filters-categories__item_active {
          background: #fff;
          color: #000;
        }
        body #app .phone .ravito-filters-price__input {
          border-radius: 1.031vh;
          background: rgba(118, 118, 128, 0.24);
        }
        body #app .phone .ravito-filters-price__input.ravito-input_focused {
          border-color: #ffb110;
          background: rgba(118, 118, 128, 0.32);
          box-shadow: none;
        }
        body #app .phone .ravito-filters-tags__item,
        body #app .phone .ravito-filters-tags__item-thumbler,
        body #app .phone .ravito-filters-switches__item-title {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .ravito-filters-tags__item-thumbler_button {
          border-color: rgba(0, 0, 0, 0);
          background: rgba(118, 118, 128, 0.32);
        }
        body #app .phone .ravito-filters-tags__item-thumbler_button_active {
          border-color: rgba(0, 0, 0, 0);
          background: #30d158;
        }
        body #app .phone .ravito-filters-tags__item-thumbler_button-circle,
        body #app .phone .ravito-filters-tags__item-thumbler_button_active .ravito-filters-tags__item-thumbler_button-circle {
          background: #fff;
        }
        body #app .phone .ravito-filters-switches__item-switch {
          background: rgba(118, 118, 128, 0.32);
        }
        body #app .phone .ravito-filters-switches__item_active .ravito-filters-switches__item-switch {
          background: #30d158;
        }
        body #app .phone .ravito-filters-switches__item-switch-round,
        body #app .phone .ravito-filters-switches__item_active .ravito-filters-switches__item-switch-round {
          background: #fff;
        }
        body #app .phone .ravito-filters__footer {
          border-radius: 1.768vh;
          background: #2c2c2e;
        }
        body #app .phone .ravito-filters__footer-btn {
          border: none;
          border-radius: 1.768vh !important;
          background: #fff;
          box-shadow: none;
          color: #000;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .ravito-filters__footer-btn_red {
          background: rgba(255, 69, 58, 0.18);
          color: #ff453a;
        }
        body #app .phone .ravito-filters__shadow {
          background: linear-gradient(270deg, rgba(0, 0, 0, 0), rgba(0, 0, 0, 0.6));
        }
        body #app .phone .ravito-ad-viewer__title {
          border-bottom-color: rgba(84, 84, 88, 0.6);
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .ravito-ad-viewer-info__head,
        body #app .phone .ravito-ad-viewer-info__cost-container,
        body #app .phone .ravito-ad-viewer-details {
          border-bottom-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .ravito-ad-viewer__stats,
        body #app .phone .ravito-ad-viewer__publisher {
          border-top-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .ravito-ad-viewer-info__head-title {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .ravito-ad-viewer-info_top .ravito-ad-viewer-info__head-title {
          color: #ffb110;
        }
        body #app .phone .ravito-ad-viewer-info__vip-tag,
        body #app .phone .ravito-ad-viewer-info__category {
          border-radius: 1.031vh;
          font-size: 0.958vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ad-viewer-info__cost {
          color: #fff;
          font-size: 2.946vh;
          font-weight: 700;
        }
        body #app .phone .ravito-ad-viewer-info__state-cost {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 500;
          opacity: 1;
        }
        body #app .phone .ravito-ad-viewer-info__contact {
          border-radius: 1.473vh;
          background-color: #1c1c1e;
        }
        body #app .phone .ravito-ad-viewer-info__contact__player {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ad-viewer-info__contact__status {
          border-radius: 50%;
          background: #ff453a;
        }
        body #app .phone .ravito-ad-viewer-info__contact__status_online {
          background: #30d158;
        }
        body #app .phone .ravito-ad-viewer-info__head-stats_likes,
        body #app .phone .ravito-ad-viewer-info__head-stats_views,
        body #app .phone .ravito-ad-viewer__stats-likes,
        body #app .phone .ravito-ad-viewer__stats-views {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .ravito-ad-viewer-details__description__label,
        body #app .phone .ravito-ad-viewer-params-vehicle .ravito-ad-viewer-params-title {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 600;
          opacity: 1;
        }
        body #app .phone .ravito-ad-viewer-details__description__value {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .ravito-ad-viewer-param-header__label {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .ravito-ad-viewer-param__value {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ad-viewer-slider__preview-placeholder-text,
        body #app .phone .ravito-ads-card__image-placeholder-text,
        body #app .phone .ravito-my-ads-card__image-placeholder-text {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ad-viewer-slider__slide-placeholder {
          background: rgba(118, 118, 128, 0.18);
        }
        body #app .phone .ravito-ad-button {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 500;
        }
        body #app .phone .ravito-ad-button__text_secondary {
          color: rgba(235, 235, 245, 0.6);
        }
        body #app .phone .ravito-ad-viewer__publisher-container {
          border-radius: 1.179vh;
        }
        body #app .phone .ravito-warning-badge {
          border-radius: 1.031vh;
          background-color: rgba(255, 69, 58, 0.16);
        }
        body #app .phone .ravito-warning-badge__text {
          color: #ff453a;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .ravito-my-ads-card {
          border-radius: 1.62vh;
          background-color: #1c1c1e;
        }
        body #app .phone .ravito-my-ads-card_hoverable.ravito-my-ads-card:hover {
          background-color: #2c2c2e;
        }
        body #app .phone .ravito-my-ads-card_rejected {
          background-color: rgba(255, 69, 58, 0.16);
        }
        body #app .phone .ravito-my-ads-card__image-content,
        body #app .phone .ravito-my-ads-card__image-moderation,
        body #app .phone .ravito-my-ads-card__image_rejected {
          border-radius: 1.62vh 1.62vh 0 0;
        }
        body #app .phone .ravito-my-ads-card__top_gold {
          border-radius: 0.884vh;
        }
        body #app .phone .ravito-my-ads-card__top-text {
          font-size: 0.958vh;
          font-weight: 700;
        }
        body #app .phone .ravito-my-ads-card__meta {
          border-bottom-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .ravito-my-ads-card__meta__condition,
        body #app .phone .ravito-my-ads-card__meta__evaluations__likes,
        body #app .phone .ravito-my-ads-card__meta__evaluations__views {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .ravito-my-ads-card__name {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .ravito-my-ads-card__cost {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .ravito-my-ads-card__button {
          border: none;
          background: rgba(118, 118, 128, 0.32);
        }
        body #app .phone .ravito-my-ads-card__button_delete {
          background: rgba(255, 69, 58, 0.18);
        }
        body #app .phone .ravito-my-ads__button {
          border-radius: 1.768vh;
          background: #0a84ff;
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
          transition: background-color 0.2s ease;
        }
        body #app .phone .ravito-my-ads__button:hover {
          background: #3a9bff;
          color: #fff;
        }
        body #app .phone .ravito-term-modal,
        body #app .phone .ravito-delete-modal,
        body #app .phone .ravito-my-ads-raise {
          background: rgba(0, 0, 0, 0.6);
        }
        body #app .phone .ravito-term-modal__content,
        body #app .phone .ravito-delete-modal__content,
        body #app .phone .ravito-my-ads-raise__content {
          border-radius: 2.504vh;
          background-color: #1c1c1e;
          box-shadow: 0 0.737vh 2.946vh rgba(0, 0, 0, 0.5), inset 0 0 0 0.074vh rgba(255, 255, 255, 0.08);
        }
        body #app .phone .ravito-term-modal__title,
        body #app .phone .ravito-delete-modal__title,
        body #app .phone .ravito-my-ads-raise__title {
          border-radius: 2.504vh 2.504vh 0 0;
          background-color: rgba(0, 0, 0, 0);
          box-shadow: none;
          color: #fff;
          font-size: 1.473vh;
          font-weight: 700;
        }
        body #app .phone .ravito-term-modal__subtitle,
        body #app .phone .ravito-delete-modal__subtitle,
        body #app .phone .ravito-term-modal__slider-hint {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
        }
        body #app .phone .ravito-term-modal__button,
        body #app .phone .ravito-delete-modal__button,
        body #app .phone .ravito-my-ads-raise__button {
          border-radius: 1.768vh;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .ravito-term-modal__button:first-child,
        body #app .phone .ravito-delete-modal__button,
        body #app .phone .ravito-my-ads-raise__button {
          background: rgba(118, 118, 128, 0.24);
          color: #fff;
        }
        body #app .phone .ravito-term-modal__button:last-child {
          background-color: #fff;
          color: #000;
        }
        body #app .phone .ravito-delete-modal__button:last-child {
          background: #ff453a;
          color: #fff;
          font-size: 1.252vh;
        }
        body #app .phone .ravito-my-ads-raise__button:last-child {
          border-radius: 1.768vh;
          background: #ffb110;
          color: #000;
          font-size: 1.252vh;
        }
        body #app .phone .ravito-term-modal__total-price,
        body #app .phone .ravito-my-ads-raise__total-price {
          border-radius: 1.179vh;
        }
        body #app .phone .ravito-term-modal__total-price_title,
        body #app .phone .ravito-my-ads-raise__total-price__title {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 400;
        }
        body #app .phone .ravito-term-modal__total-price_content,
        body #app .phone .ravito-my-ads-raise__total-price__content {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 700;
        }
        body #app .phone .ravito-notification {
          border-radius: 1.768vh 1.768vh 0 0;
        }
        body #app .phone .ravito-notification__text {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ad-editor-category__title,
        body #app .phone .ravito-ad-editor-item__header-title,
        body #app .phone .ravito-ad-editor-items-title,
        body #app .phone .ravito-ad-editor-title,
        body #app .phone .ravito-ad-editor-item-gallery__title,
        body #app .phone .ravito-ads-moderation__title {
          color: #fff;
          font-size: 2.062vh;
          font-weight: 700;
        }
        body #app .phone .ravito-ad-editor-item__header-way {
          color: rgba(235, 235, 245, 0.3);
          font-size: 2.062vh;
          font-weight: 700;
        }
        body #app .phone .ravito-ad-editor-item__header {
          border-bottom-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .ravito-ad-editor-category__item {
          border: none;
          border-radius: 1.768vh;
        }
        body #app .phone .ravito-ad-editor-category__item-transparency {
          border-radius: 1.768vh;
        }
        body #app .phone .ravito-ad-editor-category__item-transparency_name-text {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .ravito-ad-editor-items__item__content-title_name {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ad-editor-items__item__cost {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 500;
        }
        body #app .phone .ravito-ad-editor-item__photo__head-title,
        body #app .phone .ravito-ad-editor-item-info__header-title,
        body #app .phone .ravito-ad-editor-item__label-title {
          color: #fff;
          font-size: 1.473vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ad-editor-item__photo__head-subtitle,
        body #app .phone .ravito-ad-editor-item-info__name-title,
        body #app .phone .ravito-ad-editor-item-info__price-title,
        body #app .phone .ravito-ad-editor-item-info__price__state-cost {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
          opacity: 1;
        }
        body #app .phone .ravito-ad-editor-item__photo-background,
        body #app .phone .ravito-ad-editor-item__photo__item {
          border-radius: 1.473vh;
          background-color: #1c1c1e;
        }
        body #app .phone .ravito-ad-editor-item__photo-title {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .ravito-ad-editor-item-info__name-content,
        body #app .phone .ravito-ad-editor-item-info__price-content,
        body #app .phone .ravito-ad-editor-item__label-content {
          border-radius: 1.179vh !important;
          background: rgba(118, 118, 128, 0.24);
          box-shadow: none;
        }
        body #app .phone .ravito-ad-editor-item-info__name-content .widget-wrapper__borders,
        body #app .phone .ravito-ad-editor-item-info__name-content .widget-wrapper__light,
        body #app .phone .ravito-ad-editor-item-info__price-content .widget-wrapper__borders,
        body #app .phone .ravito-ad-editor-item-info__price-content .widget-wrapper__light,
        body #app .phone .ravito-ad-editor-item__label-content .widget-wrapper__borders,
        body #app .phone .ravito-ad-editor-item__label-content .widget-wrapper__light {
          display: none;
        }
        body #app .phone .ravito .ravito-input input,
        body #app .phone .ravito .ravito-input textarea {
          color: #fff;
          font-weight: 400;
        }
        body #app .phone .ravito .ravito-input__placeholder {
          color: rgba(235, 235, 245, 0.3);
          font-weight: 400;
        }
        body #app .phone .ravito-ad-editor-item__buttons__button-preview,
        body #app .phone .ravito-ad-editor-item__buttons__button-create {
          border-radius: 1.768vh !important;
          box-shadow: none;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .ravito-ad-editor-item__buttons__button-preview {
          background-color: rgba(118, 118, 128, 0.24);
          color: #fff;
        }
        body #app .phone .ravito-ad-editor-item__buttons__button-create {
          background-color: #fff;
          color: #000;
        }
        body #app .phone .ravito-ad-editor-item__buttons__button-preview .widget-wrapper__borders,
        body #app .phone .ravito-ad-editor-item__buttons__button-preview .widget-wrapper__light,
        body #app .phone .ravito-ad-editor-item__buttons__button-create .widget-wrapper__borders,
        body #app .phone .ravito-ad-editor-item__buttons__button-create .widget-wrapper__light {
          display: none;
        }
        body #app .phone .ravito-ad-editor-item-gallery {
          border-radius: 2.504vh 2.504vh 0 0;
          background-color: #1c1c1e;
        }
        body #app .phone .ravito-ad-editor-item-gallery__item {
          border-color: rgba(84, 84, 88, 0.6);
          border-radius: 1.179vh;
        }
        body #app .phone .ravito-ads-moderation-card {
          border-radius: 1.62vh;
          background-color: #1c1c1e;
        }
        body #app .phone .ravito-ads-moderation-card:hover {
          background-color: #2c2c2e;
        }
        body #app .phone .ravito-ads-moderation-card__image-content,
        body #app .phone .ravito-ads-moderation-card__image-moderation {
          border-radius: 1.62vh 1.62vh 0 0;
        }
        body #app .phone .ravito-ads-moderation-card__meta {
          border-bottom-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .ravito-ads-moderation-card__meta__condition,
        body #app .phone .ravito-ads-moderation-card__meta__evaluations__likes,
        body #app .phone .ravito-ads-moderation-card__meta__evaluations__views,
        body #app .phone .ravito-ads-moderation-card__name {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .ravito-ads-moderation-card__cost {
          color: #fff;
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .ravito-ads-moderation-edit,
        body #app .phone .ravito-ads-moderation-reject {
          background: rgba(0, 0, 0, 0.6);
        }
        body #app .phone .ravito-ads-moderation-edit__content,
        body #app .phone .ravito-ads-moderation-reject__content {
          border-radius: 2.504vh;
          background-color: #1c1c1e;
        }
        body #app .phone .ravito-ads-moderation-edit__title,
        body #app .phone .ravito-ads-moderation-reject__title {
          border-radius: 2.504vh 2.504vh 0 0;
          background-color: rgba(0, 0, 0, 0);
          box-shadow: none;
          color: #fff;
          font-size: 1.473vh;
          font-weight: 700;
        }
        body #app .phone .family .main-button__component {
          font-size: 1.105vh;
          letter-spacing: 0.044vh;
          text-transform: uppercase;
        }
        body #app .phone .family__header {
          border-bottom-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .family__header-tab {
          font-size: 1.252vh;
          font-weight: 600;
          letter-spacing: 0.044vh;
        }
        body #app .phone .family-main-aside__widget,
        body #app .phone .family .members-aside__widget,
        body #app .phone .family-more-info__item,
        body #app .phone .family-main-stats-item,
        body #app .phone .family-info-self-stats-progress {
          border-radius: 1.473vh;
          background: #1c1c1e;
          box-shadow: none;
        }
        body #app .phone .family-main-aside__widget_light,
        body #app .phone .family .members-aside__widget_raiting {
          background: #2c2c2e;
        }
        body #app .phone .family-main-aside__widget_red {
          background: rgba(255, 69, 58, 0.2);
        }
        body #app .phone .family-main-aside__widget {
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .family-main-aside__name {
          font-size: 2.062vh;
          font-weight: 700;
          text-transform: none;
        }
        body #app .phone .family-main-aside__divider,
        body #app .phone .family-info-main__divider {
          background-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .family-main-aside__controlls-item {
          border-radius: 50% !important;
          background: rgba(0, 0, 0, 0.45);
          box-shadow: none;
        }
        body #app .phone .family-main-aside__controlls-item .widget-wrapper__borders,
        body #app .phone .family-main-aside__controlls-item .widget-wrapper__light {
          display: none;
        }
        body #app .phone .family-main-stats-item__top-line {
          display: none;
        }
        body #app .phone .family-main-stats-item__left,
        body #app .phone .family-main-stats-item__right {
          font-size: 1.105vh;
          font-weight: 600;
          letter-spacing: 0.037vh;
        }
        body #app .phone .family-main-stats-item__right {
          font-size: 1.252vh;
        }
        body #app .phone .family-info-self-stats-progress__left-text {
          font-size: 1.62vh;
          font-weight: 700;
        }
        body #app .phone .family-info-self-stats-progress__right-text h3 {
          font-size: 1.915vh;
          font-weight: 800;
        }
        body #app .phone .family-info-self-stats-progress__right-text h4 {
          font-size: 1.031vh;
          font-weight: 700;
          letter-spacing: 0.022vh;
        }
        body #app .phone .family-tabs {
          border-bottom-color: rgba(84, 84, 88, 0.6);
        }
        body #app .phone .family .family-tabs__tab {
          border-radius: 1.326vh !important;
          box-shadow: none;
        }
        body #app .phone .family .family-tabs__tab .widget-wrapper__borders,
        body #app .phone .family .family-tabs__tab .widget-wrapper__light {
          display: none;
        }
        body #app .phone .family-tabs__button-label {
          font-size: 0.958vh;
          font-weight: 600;
          letter-spacing: 0.037vh;
        }
        body #app .phone .family-period-selector__label {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          opacity: 1;
        }
        body #app .phone .family-period-selector__selected-data {
          border: none;
          border-radius: 1.031vh;
          background: rgba(118, 118, 128, 0.24);
          color: #fff;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .family-period-selector__selected-items {
          border-radius: 1.179vh;
          background: #2c2c2e;
          box-shadow: 0 0.589vh 2.21vh rgba(0, 0, 0, 0.5);
        }
        body #app .phone .family-period-selector__selected-items-item {
          color: #fff;
          font-size: 1.105vh;
          font-weight: 500;
        }
        body #app .phone .family-more-info__item-label,
        body #app .phone .family-more-info__item-additional {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.105vh;
          font-weight: 400;
        }
        body #app .phone .family-more-info__item-value,
        body #app .phone .family-more-info__item-level {
          color: #fff;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .family-pagination__button {
          color: rgba(235, 235, 245, 0.6);
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .family-pagination__button:hover {
          color: #fff;
        }
        body #app .phone .family-pagination__button-text {
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .family-pagination__button-icon {
          border: none;
          background-color: rgba(118, 118, 128, 0.24);
        }
        body #app .phone .family .family-pagination__page-button {
          border-radius: 50% !important;
          background-color: rgba(118, 118, 128, 0.24);
          box-shadow: none;
          color: #fff;
          font-size: 1.252vh;
          font-weight: 600;
        }
        body #app .phone .family .family-pagination__page-button .widget-wrapper__borders,
        body #app .phone .family .family-pagination__page-button .widget-wrapper__light {
          display: none;
        }
        body #app .phone .family .family-pagination__page-button_active {
          background-color: #ffb110;
          color: #000;
        }
        body #app .phone .family-pagination__dots-dropdown {
          border: none;
          border-rad
        }
        body #app .phone .family-pagination__dots-dropdown {
          border: none;
          border-radius: 1.031vh;
          background: rgba(118, 118, 128, 0.24);
          color: #fff;
          font-size: 1.105vh;
          font-weight: 600;
        }
        body #app .phone .family-pagination__dots-dropdown:hover {
          background: rgba(118, 118, 128, 0.36);
        }
      `;


      (function () {
        var n = "iPhone 18 Pro Max";
        var e = "ModsLoaderIphone18ProMax";

        function o() {
          var n = document.querySelector(".phone__screen-wrapper");

          if (!n) {
            setTimeout(o, 500);
            return;
          }

          console.log(`[${e}] Инициализация ${n}...`);

          var a = document.createElement("div");
          a.className = "iph18-icons";

          var t = document.querySelectorAll(".phone-main-screen__app");

          if (t.length > 0) {
            for (var r = 0; r < t.length; r++) {
              var i = t[r];
              var d = i.querySelector(".phone-main-screen__app-img");

              if (!d) continue;

              var p = i.getAttribute("data-app-name") || "";

              var s = i.cloneNode(true);
              s.classList.add("iph18-icon");
              s.classList.add("iph18-icon_" + p);
              s.classList.add("iph18-slot-" + r);

              a.appendChild(s);
            }

            n.appendChild(a);
          }

          var l = new MutationObserver(function (n) {
            n.forEach(function (n) {
              n.addedNodes.forEach(function (n) {
                if (n.classList?.contains("phone-main-screen__app")) {
                  var e = n.getAttribute("data-app-name") || "";
                  var o = n.cloneNode(true);
                  o.classList.add("iph18-icon");
                  o.classList.add("iph18-icon_" + e);
                  a.appendChild(o);
                }
              });
            });
          });

          l.observe(document.querySelector(".phone-main-screen__apps-list") || document.body, {
            childList: true,
            subtree: true
          });
        }

        setTimeout(o, 1000);
      })();

      (function () {
        var n = document.createElement("style");
        n.innerHTML = o;
        document.head.appendChild(n);
        console.log(`[${e}] Стили ${n} применены`);
      })();
    })();
  })();

  (() => {
    (function () {
      var n = "Калькулятор";
      var e = "ModsLoaderCalculator";

      var o = {
        display: "0",
        history: "",
        operand1: null,
        operator: null,
        waitingForOperand: false
      };

      function a() {
        var n = document.querySelector(".iph18-calc__value");
        var e = document.querySelector(".iph18-calc__history");

        if (n) {
          n.textContent = o.display;
          n.className = "iph18-calc__value";

          if (o.display.length > 9) {
            n.classList.add("iph18-calc__value_4");
          } else if (o.display.length > 7) {
            n.classList.add("iph18-calc__value_3");
          } else if (o.display.length > 5) {
            n.classList.add("iph18-calc__value_2");
          }
        }

        if (e) {
          e.textContent = o.history;
        }
      }

      function t(n) {
        if (o.waitingForOperand) {
          o.display = String(n);
          o.waitingForOperand = false;
        } else {
          o.display = o.display === "0" ? String(n) : o.display + n;
        }

        if (o.display.length > 12) {
          o.display = o.display.substring(0, 12);
        }

        a();
      }

      function r(n) {
        var e = parseFloat(o.display);

        if (o.operator && o.waitingForOperand) {
          o.operator = n;
          o.history = o.operand1 + " " + n;
          a();
          return;
        }

        if (o.operand1 === null) {
          o.operand1 = e;
        } else if (o.operator) {
          var t = i(o.operand1, e, o.operator);
          o.operand1 = t;
          o.display = String(t);
        }

        o.waitingForOperand = true;
        o.operator = n;
        o.history = o.operand1 + " " + n;
        a();
      }

      function i(n, e, o) {
        switch (o) {
          case "+": return n + e;
          case "-": return n - e;
          case "×": return n * e;
          case "÷": return e !== 0 ? n / e : "Ошибка";
          default: return e;
        }
      }

      function d(n) {
        var e = n.target.closest(".iph18-calc__key");

        if (!e) return;

        var o = e.getAttribute("data-key");

        if (!o) return;

        switch (o) {
          case "0": case "1": case "2": case "3": case "4":
          case "5": case "6": case "7": case "8": case "9":
            t(o);
            break;
          case ".":
            if (!o.display.includes(".")) {
              o.display += ".";
            }
            break;
          case "+": case "-": case "×": case "÷":
            r(o);
            break;
          case "=":
            if (o.operator && !o.waitingForOperand) {
              var a = parseFloat(o.display);
              var t = i(o.operand1, a, o.operator);
              o.display = String(t);
              o.history = o.operand1 + " " + o.operator + " " + a + " =";
              o.operand1 = t;
              o.operator = null;
              o.waitingForOperand = true;
              a();
            }
            break;
          case "AC":
            o.display = "0";
            o.history = "";
            o.operand1 = null;
            o.operator = null;
            o.waitingForOperand = false;
            a();
            break;
          case "+/-":
            o.display = String(parseFloat(o.display) * -1);
            a();
            break;
          case "%":
            o.display = String(parseFloat(o.display) / 100);
            a();
            break;
        }
      }

      function p() {
        var n = document.querySelector(".iph18-screen");
        if (!n) return;

        n.addEventListener("click", d);
      }

      var s = setInterval(function () {
        if (document.querySelector(".iph18-screen")) {
          clearInterval(s);
          p();
        }
      }, 500);
    })();
  })();

  (() => {
    (function () {
      var n = "Dragy";
      var e = "ModsLoaderDragy";

      var o = {
        state: "wait",
        speed: 0,
        timer: 0,
        distance: 0,
        acceleration: 0,
        maxSpeed: 0,
        startTime: null,
        intervalId: null
      };

      function a() {
        var n = document.querySelector(".iph18-dragy__speed");
        var e = document.querySelector(".iph18-dragy__status");
        var a = document.querySelector(".iph18-dragy__timer");
        var t = document.querySelector(".iph18-dragy__button");
        var r = document.querySelector(".iph18-dragy__row-value");

        if (n) n.textContent = o.speed.toFixed(0);
        if (e) e.textContent = o.state === "wait" ? "Ожидание" : o.state === "armed" ? "Готов" : o.state === "running" ? "Замер" : "Завершено";
        if (a) a.textContent = o.timer.toFixed(2) + " с";
        if (t) t.textContent = o.state === "wait" ? "НАЧАТЬ" : o.state === "armed" ? "СТАРТ" : o.state === "running" ? "СТОП" : "СБРОС";
        if (r) r.textContent = o.distance.toFixed(2) + " м";

        var i = document.querySelector(".iph18-screen_dragy");
        if (i) {
          i.classList.remove("iph18-dragy_wait", "iph18-dragy_armed", "iph18-dragy_running", "iph18-dragy_done");
          i.classList.add("iph18-dragy_" + o.state);
        }
      }

      function t() {
        o.state = "running";
        o.startTime = Date.now();
        o.timer = 0;
        o.distance = 0;
        o.maxSpeed = 0;

        o.intervalId = setInterval(function () {
          var n = (Date.now() - o.startTime) / 1000;
          o.timer = n;

          o.speed = Math.min(o.speed + Math.random() * 5, 300);
          o.distance += o.speed / 3.6 * 0.1;

          if (o.speed > o.maxSpeed) o.maxSpeed = o.speed;

          a();

          if (n >= 20) {
            u();
          }
        }, 100);
      }

      function u() {
        clearInterval(o.intervalId);
        o.state = "done";
        a();
      }

      function y() {
        o.state = "wait";
        o.speed = 0;
        o.timer = 0;
        o.distance = 0;
        o.maxSpeed = 0;
        a();
      }

      function m(n) {
        var e = n.target.closest(".iph18-dragy__button");
        if (!e) return;

        switch (o.state) {
          case "wait":
            o.state = "armed";
            a();
            break;
          case "armed":
            t();
            break;
          case "running":
            u();
            break;
          case "done":
            y();
            break;
        }
      }

      function w() {
        var n = document.querySelector(".iph18-screen_dragy");
        if (!n) return;

        n.addEventListener("click", m);
        a();
      }

      var z = setInterval(function () {
        if (document.querySelector(".iph18-screen_dragy")) {
          clearInterval(z);
          w();
        }
      }, 500);
    })();
  })();

  (() => {
    (function () {
      var n = "Сборки";
      var e = "ModsLoaderSborki";

      var o = [
        { name: "Liquid Glass", version: "1.0.0", author: "Unforget Company", description: "Стеклянный интерфейс" },
        { name: "Radmir RP", version: "2.5.0", author: "Radmir Team", description: "Классический HUD" },
        { name: "iPhone 18", version: "3.0.0", author: "Sever System", description: "Мобильный интерфейс" },
        { name: "Speedometer", version: "1.2.0", author: "ModsLoader", description: "Спидометр" }
      ];

      function a() {
        var n = document.querySelector(".iph18-sborki-list");
        if (!n) return;

        var e = "";

        for (var a = 0; a < o.length; a++) {
          var t = o[a];

          e += `
            <div class="iph18-sborka-item" data-index="${a}">
              <div class="iph18-sborka-item__info">
                <div class="iph18-sborka-item__name">${t.name}</div>
                <div class="iph18-sborka-item__version">v${t.version}</div>
                <div class="iph18-sborka-item__author">${t.author}</div>
                <div class="iph18-sborka-item__description">${t.description}</div>
              </div>
              <div class="iph18-sborka-item__button">Установить</div>
            </div>
          `;
        }

        n.innerHTML = e;
      }

      function t(n) {
        var e = n.target.closest(".iph18-sborka-item__button");
        if (!e) return;

        var a = e.closest(".iph18-sborka-item");
        if (!a) return;

        var t = parseInt(a.getAttribute("data-index"), 10);
        var r = o[t];

        if (r) {
          console.log(`[${n}] Установка сборки: ${r.name}`);
          i.notification.show(`Установка "${r.name}"...`, "info", 2000);
        }
      }

      function r() {
        var n = document.querySelector(".iph18-screen_sborki");
        if (!n) return;

        a();
        n.addEventListener("click", t);
      }

      var i = setInterval(function () {
        if (document.querySelector(".iph18-screen_sborki")) {
          clearInterval(i);
          r();
        }
      }, 500);
    })();
  })();

  (() => {
    (function () {
      var n = "Настройки";
      var e = "ModsLoaderSettings";

      var o = {
        theme: "dark",
        notifications: true,
        sound: true,
        vibration: false
      };

      function a() {
        try {
          var n = localStorage.getItem("iph18-settings");
          if (n) {
            o = JSON.parse(n);
          }
        } catch (n) {
          console.error(`[${e}] Ошибка загрузки настроек:`, n);
        }
      }

      function t() {
        try {
          localStorage.setItem("iph18-settings", JSON.stringify(o));
        } catch (n) {
          console.error(`[${e}] Ошибка сохранения настроек:`, n);
        }
      }

      function r() {
        var n = document.querySelectorAll(".iph18-settings-item");

        n.forEach(function (n) {
          var e = n.getAttribute("data-setting");
          if (!e) return;

          var a = n.querySelector(".iph18-settings-item__value");
          if (!a) return;

          if (typeof o[e] === "boolean") {
            a.textContent = o[e] ? "Вкл" : "Выкл";
            n.classList.toggle("iph18-settings-item_active", o[e]);
          } else {
            a.textContent = o[e];
          }
        });
      }

      function i(n) {
        var e = n.target.closest(".iph18-settings-item");
        if (!e) return;

        var a = e.getAttribute("data-setting");
        if (!a) return;

        if (typeof o[a] === "boolean") {
          o[a] = !o[a];
        } else if (a === "theme") {
          o.theme = o.theme === "dark" ? "light" : "dark";
        }

        t();
        r();
      }

      function d() {
        var n = document.querySelector(".iph18-screen_settings");
        if (!n) return;

        a();
        r();
        n.addEventListener("click", i);
      }

      var p = setInterval(function () {
        if (document.querySelector(".iph18-screen_settings")) {
          clearInterval(p);
          d();
        }
      }, 500);
    })();
  })();

  (() => {
    (function () {
      var n = "Звонки";
      var e = "ModsLoaderCalls";

      var o = [];

      function a() {
        var n = document.querySelector(".iph18-calls-list");
        if (!n) return;

        if (o.length === 0) {
          n.innerHTML = '<div class="iph18-calls-empty">Нет звонков</div>';
          return;
        }

        var e = "";

        for (var a = 0; a < o.length; a++) {
          var t = o[a];

          e += `
            <div class="iph18-call-item" data-index="${a}">
              <div class="iph18-call-item__avatar">${t.name.charAt(0).toUpperCase()}</div>
              <div class="iph18-call-item__info">
                <div class="iph18-call-item__name">${t.name}</div>
                <div class="iph18-call-item__time">${t.time}</div>
              </div>
              <div class="iph18-call-item__type iph18-call-item__type_${t.type}">
                ${t.type === "incoming" ? "Входящий" : t.type === "outgoing" ? "Исходящий" : "Пропущенный"}
              </div>
            </div>
          `;
        }

        n.innerHTML = e;
      }

      function t(n, e, a) {
        o.unshift({
          name: n,
          time: e || new Date().toLocaleTimeString(),
          type: a || "incoming"
        });

        if (o.length > 50) o.pop();

        a();
      }

      function r(n) {
        var e = n.target.closest(".iph18-call-item");
        if (!e) return;

        var a = parseInt(e.getAttribute("data-index"), 10);
        var t = o[a];

        if (t) {
          console.log(`[${e}] Звонок: ${t.name}`);
        }
      }

      function i() {
        var n = document.querySelector(".iph18-screen_calls");
        if (!n) return;

        a();
        n.addEventListener("click", r);
      }

      var d = setInterval(function () {
        if (document.querySelector(".iph18-screen_calls")) {
          clearInterval(d);
          i();
        }
      }, 500);
    })();
  })();

  (() => {
    (function () {
      var n = "Сообщения";
      var e = "ModsLoaderMessages";

      var o = [];

      function a() {
        var n = document.querySelector(".iph18-messages-list");
        if (!n) return;

        if (o.length === 0) {
          n.innerHTML = '<div class="iph18-messages-empty">Нет сообщений</div>';
          return;
        }

        var e = "";

        for (var a = 0; a < o.length; a++) {
          var t = o[a];

          e += `
            <div class="iph18-message-item" data-index="${a}">
              <div class="iph18-message-item__avatar">${t.name.charAt(0).toUpperCase()}</div>
              <div class="iph18-message-item__info">
                <div class="iph18-message-item__name">${t.name}</div>
                <div class="iph18-message-item__text">${t.text}</div>
              </div>
              <div class="iph18-message-item__time">${t.time}</div>
            </div>
          `;
        }

        n.innerHTML = e;
      }

      function t(n, e) {
        o.unshift({
          name: n,
          text: e,
          time: new Date().toLocaleTimeString()
        });

        if (o.length > 50) o.pop();

        a();
      }

      function r(n) {
        var e = n.target.closest(".iph18-message-item");
        if (!e) return;

        var a = parseInt(e.getAttribute("data-index"), 10);
        var t = o[a];

        if (t) {
          console.log(`[${e}] Сообщение от: ${t.name}`);
        }
      }

      function i() {
        var n = document.querySelector(".iph18-screen_messages");
        if (!n) return;

        a();
        n.addEventListener("click", r);
      }

      var d = setInterval(function () {
        if (document.querySelector(".iph18-screen_messages")) {
          clearInterval(d);
          i();
        }
      }, 500);
    })();
  })();

  (function () {
    var n = setInterval(function () {
      if (
        typeof window.interface === "function" &&
        window.interface("Hud") &&
        window.interface("Hud").info
      ) {
        clearInterval(n);
        console.log("[ModsLoader] Игра загружена, запуск модулей...");

        setTimeout(function () {
          if (window.modsLoader && window.modsLoader.exchange) {
            window.modsLoader.exchange.emit("ModsLoader:AllModulesLoaded");
          }
        }, 2000);
      }
    }, 500);
  })();
})();
