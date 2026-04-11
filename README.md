def secure_transaction(user, tx, request, token):
    user_id, session_risk_score = validate_request(token, request)

    features = build_features(user, tx)

    risk_ml, breakdown = risk_engine(features)

    total_risk = session_risk_score + risk_ml

    decision = decision_engine(total_risk)

    if decision == "BLOCK":
        block_transaction(tx)

    elif decision == "STEP_UP":
        step_up_auth(user)

    return decision, total_risk, breakdowndef step_up_auth(user):
    send_otp(user.phone)

    if verify_otp():
        return True

    raise Exception("Autenticación fallida")def decision_engine(risk):
    if risk < 40:
        return "ALLOW"

    elif risk < 80:
        return "STEP_UP"  # pedir 2FA

    else:
        return "BLOCK"Login / Transacción
        ↓
def validate_request(token, request):
    data = jwt.decode(token, SECRET)

    user_id = data["user_id"]
    device_id = data["device_id"]

    # 🔐 verificar dispositivo
    if not is_known_device(user_id, device_id):
        raise Exception("Dispositivo no reconocido 🚨")

    # 🧠 calcular riesgo de sesión
    session_score = session_risk(user_id, request)

    # 🤖 score antifraude global
    behavior_score = user_behavior_score(user_id)

    total_risk = session_score + behavior_score

    return user_id, total_risk🔐 Identity Layer (JWT + Device Binding)
        ↓
🧠 Risk Engine (ML + reglas + anomalías)
        ↓
⚖️ Decision Engine
        ↓
✅ Aprobar | 🔐 Step-up | 🚫 Bloqueardef register_device(user_id, request):
    device = {
        "user_agent": request.headers.get("user-agent"),
        "ip": request.client.host,
        "lang": request.headers.get("accept-language")
    }

    device_id = hash(str(device))
    save_device(user_id, device_id)

    return device_iddef create_token(user_id, device_id, risk_profile):
    return jwt.encode({
        "user_id": user_id,
        "device_id": device_id,
        "risk_profile": risk_profile,
        "iat": time.time()
    }, SECRET)def detect_token_hijack(user_id, request):
    if multiple_ips(user_id):
        return 80

    if geo_jump(user_id, request):
        return 70

    return 0def refresh_token(old_token):
    revoke(old_token)
    return create_new_token()def is_revoked(token):
    return redis.get(token) is not NoneAPI → Auth Layer → Risk Engine → Decision Engine
              ↓
         Redis (tokens)
              ↓
         S3 (logs ML)
              ↓
         Entrenamiento
