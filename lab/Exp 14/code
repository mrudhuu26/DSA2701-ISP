import hmac, hashlib
key = b"classroom-demo-key"
message = b"Transfer request: 500"
tag = hmac.new(key, message, hashlib.sha256).hexdigest()
received = hmac.new(key, message, hashlib.sha256).hexdigest()
print("HMAC:", tag)
print("Verified:", hmac.compare_digest(tag, received))
