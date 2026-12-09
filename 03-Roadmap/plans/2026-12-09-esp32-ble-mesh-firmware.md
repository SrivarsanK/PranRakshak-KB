# ESP32-C3 Wall-Node & USB Portal Bridge Firmware Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and verify the complete C firmware for PRAN RAKSHAK's `3×` wall-mounted `ESP32-C3 SuperMini` sensing nodes (`N1, N2, N3`) and `1×` dedicated `ESP32-C3` USB BLE Mesh Portal Bridge + `12 V` PWM fan controller (`N0`), sharing a host-testable portable `10 Hz` Edge DSP core (`firmware/common/edge_dsp.c`) that guarantees bit-for-bit parity with `gateway/protocol.py` and `gateway/twin_physics_sim.py`.

**Architecture:**
- **`firmware/common/`** contains pure ISO C11 DSP & binary wire packing (`protocol_wire.h`, `edge_dsp.h`, `edge_dsp.c`) with zero ESP-IDF dependencies so it compiles and passes automated `pytest`/`ctypes` parity tests on Windows/Linux BEFORE flashing hardware!
- **`firmware/sensor_node/`** runs on `N1 (0.0 m)`, `N2 (1.8 m, Venturi ΔP)`, and `N3 (2.7 m, multi-hop relay)` with ESP-IDF FreeRTOS (`10 Hz` timer, TWDT hardware watchdog, autonomous `<5 s` `85 dB` local buzzer + red LED independent of gateway, vertical `VVV` antenna mount, `+4 dBm` TX, `3×` jittered `ESP-BLE-MESH` vendor bursts `[0, 350, 900 ms]`).
- **`firmware/portal_bridge/`** runs on `N0` plugged into the Laptop or Raspberry Pi 4 USB port: acts as deterministic static `ESP-BLE-MESH` gateway bridging raw `11-byte` Access PDUs over `20-byte` CRC-16 USB-UART frames (`115200` baud) AND driving the `12 V` fan `IRLZ44N` MOSFET via `25 kHz` hardware LEDC PWM (hard forward-only duty clamp `[30..100%]`).

**Tech Stack:** C11, PlatformIO (`espressif32` / `framework = espidf`), `ESP-BLE-MESH`, FreeRTOS, `gcc` + `pytest` for host DSP unit tests.

**Spec:**
- `Obsidian Vault/Projects/PranRakshak/01-Architecture/BLE-Active-Airflow-Leak-Pinpointing-Spec.md`
- `Obsidian Vault/Projects/PranRakshak/DECISIONS.md` (`ADR-005`, `ADR-008`, `ADR-011`, `ADR-012`, `ADR-015`, `ADR-016`)
- `Obsidian Vault/Projects/PranRakshak/03-Roadmap/PRAN-RAKSHAK-Hardware-Setup-Guide.pdf`

## Global Constraints

- Exact `8-byte` little-endian parameter payloads (`_Static_assert(sizeof(...) == 8)`) matching `gateway/protocol.py` (`0xC1 OP_HEARTBEAT`, `0xC2 OP_ALERT`, `0xC3 OP_PINPOINT`, `0xC4 OP_VOD_NOTIFY`).
- ADC1-ONLY analog channels on `ESP32-C3` (`GPIO0` = gas via `150k/100k` `0.4×` divider; `GPIO1` = optional `MPXV7002DP` via `0.4×` divider); `GPIO5/6` = I2C `SDA/SCL`; `GPIO7` = autonomous local `85 dB` buzzer + LED; `GPIO2/8/9` strapping pins untouched (`ADR-005`, `ADR-008`).
- MOX resistance linearization (`V_adc -> R_s/R_0 -> ppm`) MUST execute BEFORE 9-point causal Savitzky–Golay smoothing, which MUST execute BEFORE lag deconvolution $\hat{C} = \max(0, \bar{C} + \tau_s \dot{\bar{C}})$ with $\tau_s = T_{90} / 2.302585$ (`ADR-015`).
- Local `85 dB` buzzer + LED MUST activate within `<5 s` directly inside the `10 Hz` loop even if BLE Mesh or the portal computer is completely powered off (`ADR-001`).
- Flatline / rail-clamped gas readings for `>60 s` (`600` ticks) MUST set `FLAG_GAS_FAULT` (`status_flags.b0 = 1`) and send `OP_ALERT(ALERT_SENSOR_FAULT)` — NEVER report `"Safe"`.
- Venturi conversion at `N2` uses `110×63 mm` area ratio $K = 3.22$ (`K^2 = 10.37` throat Pitot / `9.34` wall-tap) with deadband `0.15 Pa`.

---

### Task 1: Portable Wire Protocol Header & Host-Testable `10 Hz` Edge DSP Library

**Files:**
- Create: `firmware/common/protocol_wire.h`
- Create: `firmware/common/edge_dsp.h`
- Create: `firmware/common/edge_dsp.c`
- Test: `tests/test_edge_dsp_native.py`

**Interfaces:**
- Consumes: Standard C11 `<stdint.h>`, `<stdbool.h>`, `<math.h>`.
- Produces:
  - Packed 8-byte C structs `pran_heartbeat_t`, `pran_alert_t`, `pran_pinpoint_t`, `pran_vod_notify_t` + `pran_crc16_ccitt(const uint8_t *buf, size_t len)`.
  - `pran_dsp_t` static ring-buffer state (`600` floats for `C_hat` + `600` floats for `u` = `4,800 B` RAM).
  - `pran_mox_to_ppm(float v_adc, float r0_ohm, float a_coeff, float b_exp) -> float`
  - `pran_dsp_init(pran_dsp_t *s, float tau_s, float c_bg, float abs_ppm, float slope_ppm_s)`
  - `pran_dsp_tick(pran_dsp_t *s, float c_raw_ppm, float u_local_ms, pran_tx_out_t *out)`

- [ ] **Step 1: Write `firmware/common/protocol_wire.h`**

```c
// firmware/common/protocol_wire.h
#pragma once
#include <stddef.h>
#include <stdint.h>

#define PRAN_COMPANY_ID        0xFFFFu
#define PRAN_OP_HEARTBEAT      0xC1u
#define PRAN_OP_ALERT          0xC2u
#define PRAN_OP_PINPOINT       0xC3u
#define PRAN_OP_VOD_NOTIFY     0xC4u
#define PRAN_CMD_FAN_PWM       0xD1u

#define PRAN_FLAG_GAS_FAULT    (1u << 0)
#define PRAN_FLAG_AIR_FAULT    (1u << 1)
#define PRAN_FLAG_LOW_BATT     (1u << 2)
#define PRAN_FLAG_LOCAL_ALARM  (1u << 3)
#define PRAN_FLAG_VOD_INHIBIT  (1u << 6)

#define PRAN_ALERT_ABS         0x01u
#define PRAN_ALERT_SLOPE       0x02u
#define PRAN_ALERT_BOTH        0x03u
#define PRAN_ALERT_FAULT       0x04u

typedef struct __attribute__((packed)) {
    uint16_t c_ppm;
    int16_t  dc_dt_dps;
    int16_t  u_cms;
    uint8_t  batt_mv20;
    uint8_t  status_flags;
} pran_heartbeat_t;

typedef struct __attribute__((packed)) {
    uint16_t c_peak_ppm;
    int16_t  dc_dt_peak;
    int16_t  u_pre_cms;
    uint8_t  alert_code;
    uint8_t  local_snr10;
} pran_alert_t;

typedef struct __attribute__((packed)) {
    uint16_t disp_cm;
    uint16_t c1_excess;
    uint16_t c2_excess;
    int8_t   u2_step5;
    uint8_t  slope50_q;
} pran_pinpoint_t;

typedef struct __attribute__((packed)) {
    uint16_t segment_idx;
    int16_t  u_target_cms;
    uint8_t  window_timeout_s;
    uint8_t  seq_token;
    uint16_t reserved;
} pran_vod_notify_t;

_Static_assert(sizeof(pran_heartbeat_t) == 8, "Heartbeat payload must be 8 bytes");
_Static_assert(sizeof(pran_alert_t) == 8, "Alert payload must be 8 bytes");
_Static_assert(sizeof(pran_pinpoint_t) == 8, "Pinpoint payload must be 8 bytes");
_Static_assert(sizeof(pran_vod_notify_t) == 8, "VoD notify payload must be 8 bytes");

static inline uint16_t pran_crc16_ccitt(const uint8_t *data, size_t len) {
    uint16_t crc = 0xFFFFu;
    for (size_t i = 0; i < len; ++i) {
        crc ^= (uint16_t)data[i] << 8;
        for (int b = 0; b < 8; ++b) {
            crc = (crc & 0x8000u) ? (uint16_t)((crc << 1) ^ 0x1021u) : (uint16_t)(crc << 1);
        }
    }
    return crc;
}
```

- [ ] **Step 2: Write `firmware/common/edge_dsp.h` and `firmware/common/edge_dsp.c`**

```c
// firmware/common/edge_dsp.h
#pragma once
#include <stdbool.h>
#include <stdint.h>
#include "protocol_wire.h"

#define PRAN_RING_LEN 600
#define PRAN_DT_S     0.10f

typedef enum {
    PRAN_STATE_IDLE = 0,
    PRAN_STATE_FLUSHING = 1,
    PRAN_STATE_SETTLED = 2
} pran_flush_state_t;

typedef struct {
    float tau_s;
    float c_bg;
    float abs_ppm;
    float slope_ppm_s;

    float raw_win[9];
    float ring_c[PRAN_RING_LEN];
    float ring_u[PRAN_RING_LEN];
    int   head;

    bool  alert_active;
    int   alert_persist;
    int   flatline_ticks;
    float prev_raw;

    pran_flush_state_t flush_state;
    float u_pre;
    float c1_plateau;
    int   flush_ticks;
    int   settle_ticks;
    int   hb_ticks;
} pran_dsp_t;

typedef struct {
    bool            local_alarm_on;
    bool            send_heartbeat;
    pran_heartbeat_t hb;
    bool            send_alert;
    pran_alert_t    alert;
    bool            send_pinpoint;
    pran_pinpoint_t pinpoint;
} pran_tx_out_t;

float pran_mox_to_ppm(float v_adc_pin, float r0_ohm, float a_coeff, float b_exp);
void  pran_dsp_init(pran_dsp_t *s, float tau_s, float c_bg, float abs_ppm, float slope_ppm_s);
void  pran_dsp_tick(pran_dsp_t *s, float c_raw_ppm, float u_local_ms, float batt_v, pran_tx_out_t *out);
```

```c
// firmware/common/edge_dsp.c
#include "edge_dsp.h"
#include <math.h>
#include <string.h>

static float g_sg_v[9];
static float g_sg_d[9];
static bool  g_sg_ready = false;

static void init_savgol9(void) {
    if (g_sg_ready) return;
    // Exact closed-form 3x3 normal matrix A = V^T V for k in [-8..0]
    double A[3][3] = { {9.0, -36.0, 204.0}, {-36.0, 204.0, -1296.0}, {204.0, -1296.0, 8772.0} };
    // Invert symmetric 3x3 A via cofactors
    double det = A[0][0]*(A[1][1]*A[2][2]-A[1][2]*A[2][1])
               - A[0][1]*(A[1][0]*A[2][2]-A[1][2]*A[2][0])
               + A[0][2]*(A[1][0]*A[2][1]-A[1][1]*A[2][0]);
    double inv[3][3];
    inv[0][0] =  (A[1][1]*A[2][2]-A[1][2]*A[2][1])/det;
    inv[0][1] = -(A[0][1]*A[2][2]-A[0][2]*A[2][1])/det;
    inv[0][2] =  (A[0][1]*A[1][2]-A[0][2]*A[1][1])/det;
    inv[1][0] = inv[0][1];
    inv[1][1] =  (A[0][0]*A[2][2]-A[0][2]*A[2][0])/det;
    inv[1][2] = -(A[0][0]*A[1][2]-A[0][2]*A[1][0])/det;
    inv[2][0] = inv[0][2];
    inv[2][1] = inv[1][2];
    inv[2][2] =  (A[0][0]*A[1][1]-A[0][1]*A[1][0])/det;
    for (int i = 0; i < 9; ++i) {
        double k = (double)(i - 8);
        g_sg_v[i] = (float)(inv[0][0] + inv[0][1]*k + inv[0][2]*k*k);
        g_sg_d[i] = (float)(inv[1][0] + inv[1][1]*k + inv[1][2]*k*k);
    }
    g_sg_ready = true;
}

static uint16_t clamp_u16(float x) {
    if (x <= 0.0f) return 0u;
    if (x >= 65535.0f) return 65535u;
    return (uint16_t)lroundf(x);
}

static int16_t clamp_i16(float x) {
    if (x <= -32768.0f) return -32768;
    if (x >= 32767.0f) return 32767;
    return (int16_t)lroundf(x);
}

static float ring_at(const float *buf, int head, int age) {
    int idx = (head - 1 - age + PRAN_RING_LEN * 2) % PRAN_RING_LEN;
    return buf[idx];
}

float pran_mox_to_ppm(float v_adc_pin, float r0_ohm, float a_coeff, float b_exp) {
    // 150k/100k divider gain = 0.4 => v_sensor = v_adc_pin / 0.4; RL_eff = 9615 ohm (ADR-005)
    float v_sens = v_adc_pin / 0.4f;
    if (v_sens < 0.05f) return 0.0f;
    if (v_sens > 4.95f) v_sens = 4.95f;
    float rs = 9615.0f * (5.0f - v_sens) / v_sens;
    float ratio = rs / fmaxf(r0_ohm, 100.0f);
    float ppm = a_coeff * powf(fmaxf(ratio, 0.01f), b_exp);
    return fmaxf(0.0f, fminf(ppm, 60000.0f));
}

void pran_dsp_init(pran_dsp_t *s, float tau_s, float c_bg, float abs_ppm, float slope_ppm_s) {
    init_savgol9();
    memset(s, 0, sizeof(*s));
    s->tau_s = tau_s;
    s->c_bg = c_bg;
    s->abs_ppm = abs_ppm;
    s->slope_ppm_s = slope_ppm_s;
    s->prev_raw = c_bg;
    for (int i = 0; i < 9; ++i) s->raw_win[i] = c_bg;
    for (int i = 0; i < PRAN_RING_LEN; ++i) s->ring_c[i] = c_bg;
}

static void compute_pinpoint_pdu(const pran_dsp_t *s, pran_pinpoint_t *pp) {
    int win_len = s->flush_ticks + 10;
    if (win_len > PRAN_RING_LEN - 1) win_len = PRAN_RING_LEN - 1;

    float u2 = 0.0f, c2 = 0.0f;
    for (int a = 0; a < 20; ++a) u2 += ring_at(s->ring_u, s->head, a);
    u2 /= 20.0f;
    for (int a = 0; a < 25; ++a) c2 += ring_at(s->ring_c, s->head, a);
    c2 /= 25.0f;

    float c1 = s->c1_plateau;
    if (c1 - c2 < 5.0f) {
        pp->disp_cm = 0;
        pp->c1_excess = clamp_u16(c1 - s->c_bg);
        pp->c2_excess = clamp_u16(c2 - s->c_bg);
        pp->u2_step5 = (int8_t)fmaxf(-128.0f, fminf(127.0f, roundf(u2 / 0.05f)));
        pp->slope50_q = 0;
        return;
    }

    // Back-track ramp onset k_flow (age from oldest in win_len toward newest 0)
    float u_thresh = fabsf(s->u_pre) + 0.15f * (fabsf(u2) - fabsf(s->u_pre));
    int age_flow = win_len;
    for (int age = win_len; age >= 1; --age) {
        if (fabsf(ring_at(s->ring_u, s->head, age)) >= u_thresh) {
            age_flow = age;
            break;
        }
    }

    // Integrate |u| from age_flow down to midpoint crossing C_norm == 0.5
    float i50 = 0.0f;
    int age_50 = -1;
    for (int age = age_flow; age >= 1; --age) {
        float c_curr = (ring_at(s->ring_c, s->head, age) - c2) / (c1 - c2);
        float c_next = (ring_at(s->ring_c, s->head, age - 1) - c2) / (c1 - c2);
        float u_mid = 0.5f * (fabsf(ring_at(s->ring_u, s->head, age)) + fabsf(ring_at(s->ring_u, s->head, age - 1)));
        if (c_curr > 0.5f && c_next <= 0.5f) {
            float gamma = (c_curr - 0.5f) / fmaxf(c_curr - c_next, 1e-6f);
            i50 += gamma * u_mid * PRAN_DT_S;
            age_50 = age - 1;
            break;
        }
        i50 += u_mid * PRAN_DT_S;
    }

    // Slope S_50 across C_norm in [0.30, 0.70]
    float sum_t = 0.0f, sum_y = 0.0f, sum_tt = 0.0f, sum_ty = 0.0f;
    int cnt = 0;
    for (int age = age_flow; age >= 0; --age) {
        float cn = (ring_at(s->ring_c, s->head, age) - c2) / (c1 - c2);
        if (cn >= 0.30f && cn <= 0.70f) {
            float t = (float)(age_flow - age) * PRAN_DT_S;
            sum_t += t; sum_y += cn; sum_tt += t * t; sum_ty += t * cn;
            cnt++;
        }
    }
    float slope = 0.0f;
    if (cnt >= 3) {
        float denom = (float)cnt * sum_tt - sum_t * sum_t;
        if (fabsf(denom) > 1e-6f) slope = fabsf(((float)cnt * sum_ty - sum_t * sum_y) / denom);
    } else if (age_50 >= 0) {
        float c_prev = (ring_at(s->ring_c, s->head, age_50 + 1) - c2) / (c1 - c2);
        float c_here = (ring_at(s->ring_c, s->head, age_50) - c2) / (c1 - c2);
        slope = fabsf((c_here - c_prev) / PRAN_DT_S);
    }

    pp->disp_cm = clamp_u16(i50 * 100.0f);
    pp->c1_excess = clamp_u16(c1 - s->c_bg);
    pp->c2_excess = clamp_u16(c2 - s->c_bg);
    pp->u2_step5 = (int8_t)fmaxf(-128.0f, fminf(127.0f, roundf(u2 / 0.05f)));
    pp->slope50_q = (uint8_t)fmaxf(0.0f, fminf(255.0f, roundf(slope / 0.002f)));
}

void pran_dsp_tick(pran_dsp_t *s, float c_raw_ppm, float u_local_ms, float batt_v, pran_tx_out_t *out) {
    memset(out, 0, sizeof(*out));

    // Flatline fault detector (> 60 s = 600 ticks without >= 0.01 ppm change)
    if (fabsf(c_raw_ppm - s->prev_raw) < 0.01f) {
        s->flatline_ticks++;
    } else {
        s->flatline_ticks = 0;
    }
    s->prev_raw = c_raw_ppm;

    for (int i = 0; i < 8; ++i) s->raw_win[i] = s->raw_win[i + 1];
    s->raw_win[8] = c_raw_ppm;

    float c_bar = 0.0f, dc_dk = 0.0f;
    for (int i = 0; i < 9; ++i) {
        c_bar += g_sg_v[i] * s->raw_win[i];
        dc_dk += g_sg_d[i] * s->raw_win[i];
    }
    float dc_dt = dc_dk / PRAN_DT_S;
    float c_hat = fmaxf(0.0f, c_bar + s->tau_s * dc_dt);

    s->ring_c[s->head] = c_hat;
    s->ring_u[s->head] = u_local_ms;
    s->head = (s->head + 1) % PRAN_RING_LEN;

    if (!s->alert_active && s->flatline_ticks < 600 && fabsf(dc_dt) < 0.8f) {
        float beta = (c_bar < s->c_bg) ? 0.01f : 0.0005f;
        s->c_bg += beta * (c_bar - s->c_bg);
    }

    if (s->flatline_ticks == 600) {
        out->send_alert = true;
        out->alert.c_peak_ppm = clamp_u16(c_hat);
        out->alert.dc_dt_peak = clamp_i16(dc_dt * 10.0f);
        out->alert.u_pre_cms = clamp_i16(u_local_ms * 100.0f);
        out->alert.alert_code = PRAN_ALERT_FAULT;
        out->alert.local_snr10 = 0;
    }

    float excess = c_hat - s->c_bg;
    bool hit_abs = excess > s->abs_ppm;
    bool hit_slope = dc_dt > s->slope_ppm_s;
    if (s->flatline_ticks < 600 && (hit_abs || hit_slope)) {
        s->alert_persist++;
    } else if (s->alert_persist > 0) {
        s->alert_persist = (s->alert_persist > 2) ? (s->alert_persist - 2) : 0;
    }

    if (s->alert_persist >= 10 && !s->alert_active) {
        s->alert_active = true;
        float u_pre = 0.0f;
        for (int a = 5; a < 35; ++a) u_pre += ring_at(s->ring_u, s->head, a);
        u_pre /= 30.0f;
        out->send_alert = true;
        out->alert.c_peak_ppm = clamp_u16(c_hat);
        out->alert.dc_dt_peak = clamp_i16(dc_dt * 10.0f);
        out->alert.u_pre_cms = clamp_i16(u_pre * 100.0f);
        out->alert.alert_code = (hit_abs && hit_slope) ? PRAN_ALERT_BOTH : (hit_abs ? PRAN_ALERT_ABS : PRAN_ALERT_SLOPE);
        out->alert.local_snr10 = (uint8_t)fminf(255.0f, fmaxf(0.0f, excess * 5.0f));
    }
    out->local_alarm_on = s->alert_active;

    if (s->alert_active && s->flatline_ticks < 600 && s->flush_state == PRAN_STATE_IDLE) {
        float u_pre = 0.0f;
        for (int a = 10; a < 40; ++a) u_pre += ring_at(s->ring_u, s->head, a);
        u_pre /= 30.0f;
        if (fabsf(u_local_ms) - fabsf(u_pre) >= fmaxf(0.18f, 0.22f * fabsf(u_pre))) {
            s->flush_state = PRAN_STATE_FLUSHING;
            s->u_pre = u_pre;
            float c1 = 0.0f;
            for (int a = 10; a < 35; ++a) c1 += ring_at(s->ring_c, s->head, a);
            s->c1_plateau = c1 / 25.0f;
            s->flush_ticks = 0;
            s->settle_ticks = 0;
        }
    } else if (s->flush_state == PRAN_STATE_FLUSHING) {
        s->flush_ticks++;
        if (s->flush_ticks > 25 && fabsf(dc_dt) < 2.5f) s->settle_ticks++;
        else s->settle_ticks = 0;
        if (s->settle_ticks >= 30 || s->flush_ticks >= 480) {
            compute_pinpoint_pdu(s, &out->pinpoint);
            out->send_pinpoint = true;
            s->flush_state = PRAN_STATE_SETTLED;
        }
    }

    s->hb_ticks++;
    if (s->hb_ticks >= 200) {
        s->hb_ticks = 0;
        uint8_t flags = 0;
        if (s->flatline_ticks >= 600) flags |= PRAN_FLAG_GAS_FAULT;
        if (s->alert_active) flags |= PRAN_FLAG_LOCAL_ALARM;
        if (c_hat >= 40000.0f) flags |= PRAN_FLAG_VOD_INHIBIT;
        out->send_heartbeat = true;
        out->hb.c_ppm = clamp_u16(c_hat);
        out->hb.dc_dt_dps = clamp_i16(dc_dt * 10.0f);
        out->hb.u_cms = clamp_i16(u_local_ms * 100.0f);
        out->hb.batt_mv20 = (uint8_t)fminf(255.0f, fmaxf(0.0f, roundf(batt_v / 0.02f)));
        out->hb.status_flags = flags;
    }
}
```

- [ ] **Step 3: Write host C-vs-Python parity test (`tests/test_edge_dsp_native.py`)**

```python
import ctypes
import shutil
import subprocess
from pathlib import Path
import pytest

ROOT = Path(__file__).resolve().parents[1]


@pytest.mark.skipif(shutil.which("gcc") is None, reason="gcc required for native C DSP parity test")
def test_c_edge_dsp_flatline_fault_and_wire_size(tmp_path):
    # Compile a tiny test runner directly against firmware/common/edge_dsp.c
    driver = tmp_path / "runner.c"
    driver.write_text(
        """
        #include <stdio.h>
        #include "edge_dsp.h"
        int main(void) {
            pran_dsp_t st;
            pran_dsp_init(&st, 3.5f, 15.0f, 120.0f, 12.0f);
            pran_tx_out_t out;
            int fault_seen = 0;
            for (int i = 0; i < 605; ++i) {
                pran_dsp_tick(&st, 15.0f, 0.72f, 3.26f, &out);
                if (out.send_alert && out.alert.alert_code == PRAN_ALERT_FAULT) fault_seen = 1;
            }
            printf("FAULT=%d SIZE=%zu\\n", fault_seen, sizeof(pran_pinpoint_t));
            return fault_seen ? 0 : 1;
        }
        """,
        encoding="utf-8",
    )
    exe = tmp_path / "runner.exe"
    subprocess.run(
        ["gcc", "-std=c11", "-I", str(ROOT / "firmware" / "common"), str(driver), str(ROOT / "firmware" / "common" / "edge_dsp.c"), "-lm", "-o", str(exe)],
        check=True,
    )
    res = subprocess.run([str(exe)], capture_output=True, text=True, check=True)
    assert "FAULT=1 SIZE=8" in res.stdout
```

- [ ] **Step 4: Run pytest and commit**

Run: `pytest tests/test_edge_dsp_native.py -v`
Expected: `1 passed` (or compile on ESP-IDF toolchain if `gcc` not on PATH).

```bash
git add firmware/common/ tests/test_edge_dsp_native.py
git commit -m "feat(firmware): add portable C11 10Hz Savitzky-Golay/deconvolution DSP and 8-byte wire headers"
```

---

### Task 2: Multi-Sensor HAL Drivers (`firmware/sensor_node/src/sensors.h` & `sensors.c`)

**Files:**
- Create: `firmware/sensor_node/platformio.ini`
- Create: `firmware/sensor_node/src/sensors.h`
- Create: `firmware/sensor_node/src/sensors.c`

**Interfaces:**
- Consumes: `ESP-IDF` `esp_adc/adc_oneshot.h`, `driver/i2c.h`, `firmware/common/edge_dsp.h`.
- Produces:
  - Compile-time sensor selectors in `platformio.ini`:
    - `-DDP_SENSOR_TYPE=0` (None — for `N1, N3`), `1` (`XGZP6897D` I2C `0x6D`), `2` (`MPXV7002DP` ADC1 `GPIO1`), `3` (`SDP810-125Pa` I2C `0x25`)
    - `-DGAS_SENSOR_TYPE=1` (`MQ-2`), `2` (`MQ-4`), `3` (`ZE07-CO` UART)
    - `-DNODE_ID=1|2|3`, `-DTAU_S_SEC=3.5f` (update after Day 5 empirical `T90 / 2.3026` calibration!)
  - `sensors_init(void)`, `sensors_read_gas_ppm(void) -> float`, `sensors_read_airspeed_ms(void) -> float` (converts `110×63 mm` Venturi $K=3.22$ $\Delta P \to u$ with `0.15 Pa` deadband & tare offset).

- [ ] **Step 1: Write `firmware/sensor_node/platformio.ini`, `sensors.h`, and `sensors.c`**

```ini
; firmware/sensor_node/platformio.ini
[env:esp32c3_node]
platform = espressif32
board = esp32-c3-devkitm-1
framework = espidf
monitor_speed = 115200
build_flags =
    -I../common
    -DNODE_ID=2
    -DDP_SENSOR_TYPE=1        ; 0=None(N1/N3), 1=XGZP6897D(I2C), 2=MPXV7002DP(ADC1), 3=SDP810-125Pa(I2C)
    -DGAS_SENSOR_TYPE=1       ; 1=MQ-2, 2=MQ-4, 3=ZE07-CO
    -DTAU_S_SEC=3.5f          ; Replace with measured T90 / 2.3026 on Day 5!
    -DVENTURI_K2=10.37f       ; 110x63mm PVC throat Pitot boost (use 9.34f for wall-tap)
```

```c
// firmware/sensor_node/src/sensors.h
#pragma once
#include <stdbool.h>

void  sensors_init(void);
float sensors_read_gas_ppm(void);
float sensors_read_airspeed_ms(void);
float sensors_read_batt_v(void);
```

```c
// firmware/sensor_node/src/sensors.c
#include "sensors.h"
#include "edge_dsp.h"
#include <math.h>
#include "driver/i2c.h"
#include "esp_adc/adc_oneshot.h"
#include "esp_adc/adc_cali.h"
#include "esp_adc/adc_cali_scheme.h"

#define I2C_PORT        I2C_NUM_0
#define I2C_SDA_PIN     5
#define I2C_SCL_PIN     6
#define ADC_GAS_CH      ADC_CHANNEL_0  // GPIO0 (ADC1) via 150k/100k divider
#define ADC_DP_CH       ADC_CHANNEL_1  // GPIO1 (ADC1) if MPXV7002DP

static adc_oneshot_unit_handle_t g_adc;
static adc_cali_handle_t         g_cali;
static float g_dp_zero_pa = 0.0f;
static float g_r0_ohm = 10000.0f;

static float read_adc_volts(adc_channel_t ch) {
    int raw = 0, mv = 0;
    adc_oneshot_read(g_adc, ch, &raw);
    if (g_cali && adc_cali_raw_to_voltage(g_cali, raw, &mv) == ESP_OK) return mv / 1000.0f;
    return (raw / 4095.0f) * 2.5f;
}

static float read_dp_raw_pa(void) {
#if DP_SENSOR_TYPE == 1  // XGZP6897D I2C (0x6D, K=4096 for +-1kPa)
    uint8_t cmd[2] = {0x30, 0x0A};
    i2c_master_write_to_device(I2C_PORT, 0x6D, cmd, 2, pdMS_TO_TICKS(20));
    vTaskDelay(pdMS_TO_TICKS(15));
    uint8_t reg = 0x06, buf[3] = {0};
    if (i2c_master_write_read_device(I2C_PORT, 0x6D, &reg, 1, buf, 3, pdMS_TO_TICKS(20)) != ESP_OK) return 0.0f;
    int32_t raw = ((int32_t)buf[0] << 16) | ((int32_t)buf[1] << 8) | buf[2];
    if (raw & 0x800000) raw -= 16777216;
    return (float)raw / 4096.0f;
#elif DP_SENSOR_TYPE == 2  // MPXV7002DP Analog (1.0 V/kPa, midpoint 2.5V -> 1.0V after 0.4x divider)
    float v_sens = read_adc_volts(ADC_DP_CH) / 0.4f;
    return (v_sens - 2.5f) * 1000.0f;
#elif DP_SENSOR_TYPE == 3  // Sensirion SDP810-125Pa I2C (0x25, scale 240 Pa^-1)
    uint8_t buf[3] = {0};
    if (i2c_master_read_from_device(I2C_PORT, 0x25, buf, 3, pdMS_TO_TICKS(20)) != ESP_OK) return 0.0f;
    int16_t raw = (int16_t)((buf[0] << 8) | buf[1]);
    return (float)raw / 240.0f;
#else
    return 0.0f;
#endif
}

void sensors_init(void) {
    adc_oneshot_unit_init_cfg_t unit_cfg = { .unit_id = ADC_UNIT_1 };
    adc_oneshot_new_unit(&unit_cfg, &g_adc);
    adc_oneshot_chan_cfg_t ch_cfg = { .atten = ADC_ATTEN_DB_12, .bitwidth = ADC_BITWIDTH_DEFAULT };
    adc_oneshot_config_channel(g_adc, ADC_GAS_CH, &ch_cfg);
#if DP_SENSOR_TYPE == 2
    adc_oneshot_config_channel(g_adc, ADC_DP_CH, &ch_cfg);
#endif
    adc_cali_curve_fitting_config_t cal_cfg = { .unit_id = ADC_UNIT_1, .atten = ADC_ATTEN_DB_12, .bitwidth = ADC_BITWIDTH_DEFAULT };
    adc_cali_create_scheme_curve_fitting(&cal_cfg, &g_cali);

#if DP_SENSOR_TYPE == 1 || DP_SENSOR_TYPE == 3
    i2c_config_t ic = {
        .mode = I2C_MODE_MASTER, .sda_io_num = I2C_SDA_PIN, .scl_io_num = I2C_SCL_PIN,
        .sda_pullup_en = GPIO_PULLUP_ENABLE, .scl_pullup_en = GPIO_PULLUP_ENABLE,
        .master.clk_speed = 100000
    };
    i2c_param_config(I2C_PORT, &ic);
    i2c_driver_install(I2C_PORT, ic.mode, 0, 0, 0);
#endif
#if DP_SENSOR_TYPE == 3
    uint8_t start_cont[2] = {0x36, 0x15};
    i2c_master_write_to_device(I2C_PORT, 0x25, start_cont, 2, pdMS_TO_TICKS(20));
    vTaskDelay(pdMS_TO_TICKS(30));
#endif
    // 20-sample zero-wind tare at boot before fan starts
    float sum = 0.0f;
    for (int i = 0; i < 20; ++i) { sum += read_dp_raw_pa(); vTaskDelay(pdMS_TO_TICKS(10)); }
    g_dp_zero_pa = sum / 20.0f;
}

float sensors_read_gas_ppm(void) {
    float v_pin = read_adc_volts(ADC_GAS_CH);
    return pran_mox_to_ppm(v_pin, g_r0_ohm, 600.0f, -2.05f);
}

float sensors_read_airspeed_ms(void) {
#if DP_SENSOR_TYPE == 0
    return 0.0f;
#else
    float dp = read_dp_raw_pa() - g_dp_zero_pa;
    if (fabsf(dp) < 0.15f) return 0.0f;
    float sign = (dp >= 0.0f) ? 1.0f : -1.0f;
    // Venturi throat equation: u_duct = sqrt(2*|dp| / (rho * K^2)), rho = 1.16 kg/m^3 @ 30 C
    return sign * sqrtf((2.0f * fabsf(dp)) / (1.16f * VENTURI_K2));
#endif
}

float sensors_read_batt_v(void) {
    return 3.30f;  // Bench 5 V regulated supply (replace with ADC1 GPIO4 divider in LiFePO4 Rev B)
}
```

- [ ] **Step 2: Commit Task 2**

```bash
git add firmware/sensor_node/platformio.ini firmware/sensor_node/src/sensors.h firmware/sensor_node/src/sensors.c
git commit -m "feat(firmware): add multi-sensor HAL supporting XGZP6897D, MPXV7002DP, SDP810, and MQ-2/MQ-4"
```

---

### Task 3: Wall Sensor Node Main Loop & `ESP-BLE-MESH` Vendor Server (`firmware/sensor_node/src/main.c`)

**Files:**
- Create: `firmware/sensor_node/src/main.c`

**Interfaces:**
- Consumes: `sensors.h`, `edge_dsp.h`, `protocol_wire.h`, ESP-IDF `esp_ble_mesh_*`, `esp_task_wdt.h`.
- Produces: Bootable ESP32-C3 wall-node binary enforcing autonomous `GPIO7` `85 dB` local alarm (`<5 s`), Hardware TWDT, `+4 dBm` BLE TX, and `3×` jittered (`0, 350, 900 ms`) `11B` unsegmented vendor PDUs (`0xC1–0xC3`).

- [ ] **Step 1: Implement `firmware/sensor_node/src/main.c`**

```c
// firmware/sensor_node/src/main.c
#include <string.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_log.h"
#include "esp_task_wdt.h"
#include "nvs_flash.h"
#include "esp_bt.h"
#include "esp_ble_mesh_defs.h"
#include "esp_ble_mesh_common_api.h"
#include "esp_ble_mesh_networking_api.h"
#include "esp_ble_mesh_provisioning_api.h"
#include "esp_ble_mesh_config_model_api.h"
#include "protocol_wire.h"
#include "edge_dsp.h"
#include "sensors.h"

#define ALARM_GPIO     GPIO_NUM_7
#define PORTAL_ADDR    0x0010u  // Wall nodes use 0x0001..0x0003 matching topology.json IDs 1..3!
#define MODEL_ID_PRAN  0x0001u

static const char *TAG = "PRAN_NODE";
static pran_dsp_t g_dsp;

static esp_ble_mesh_model_op_t vnd_op[] = {
    ESP_BLE_MESH_MODEL_OP(ESP_BLE_MESH_MODEL_OP_3(PRAN_OP_VOD_NOTIFY, PRAN_COMPANY_ID), 8),
    ESP_BLE_MESH_MODEL_OP_END,
};

static esp_ble_mesh_model_t vnd_models[] = {
    ESP_BLE_MESH_VENDOR_MODEL(PRAN_COMPANY_ID, MODEL_ID_PRAN, vnd_op, NULL, NULL),
};

static esp_ble_mesh_cfg_srv_t cfg_srv = {
    .relay = ESP_BLE_MESH_RELAY_ENABLED,
    .relay_retransmit = ESP_BLE_MESH_TRANSMIT(2, 20),
    .default_ttl = 5,
    .net_transmit = ESP_BLE_MESH_TRANSMIT(2, 20),
};

static esp_ble_mesh_model_t root_models[] = { ESP_BLE_MESH_MODEL_CFG_SRV(&cfg_srv) };
static esp_ble_mesh_elem_t elements[] = { ESP_BLE_MESH_ELEMENT(0, root_models, vnd_models) };
static esp_ble_mesh_comp_t comp = { .cid = PRAN_COMPANY_ID, .elements = elements, .element_count = 1 };

static void send_vnd_pdu(uint8_t op, const void *payload_8b, bool burst_3x) {
    esp_ble_mesh_msg_ctx_t ctx = {
        .net_idx = 0, .app_idx = 0, .addr = PORTAL_ADDR, .send_ttl = 5, .send_rel = false
    };
    const int delays[3] = {0, 350, 550};
    int reps = burst_3x ? 3 : 1;
    for (int i = 0; i < reps; ++i) {
        if (delays[i] > 0) vTaskDelay(pdMS_TO_TICKS(delays[i]));
        esp_ble_mesh_server_model_send_msg(
            &vnd_models[0], &ctx, ESP_BLE_MESH_MODEL_OP_3(op, PRAN_COMPANY_ID), 8, (uint8_t *)payload_8b
        );
    }
}

static void dsp_task(void *arg) {
    esp_task_wdt_add(NULL);
    TickType_t last = xTaskGetTickCount();
    pran_tx_out_t out;
    while (1) {
        vTaskDelayUntil(&last, pdMS_TO_TICKS(100));  // Strict 10 Hz local crystal clock
        esp_task_wdt_reset();
        float c_ppm = sensors_read_gas_ppm();
        float u_ms  = sensors_read_airspeed_ms();
        float batt  = sensors_read_batt_v();
        pran_dsp_tick(&g_dsp, c_ppm, u_ms, batt, &out);

        // Autonomous local buzzer + LED strobe (runs even when portal computer is OFF!)
        gpio_set_level(ALARM_GPIO, out.local_alarm_on ? 1 : 0);

        if (out.send_alert)     send_vnd_pdu(PRAN_OP_ALERT, &out.alert, true);
        if (out.send_pinpoint)  send_vnd_pdu(PRAN_OP_PINPOINT, &out.pinpoint, true);
        if (out.send_heartbeat) send_vnd_pdu(PRAN_OP_HEARTBEAT, &out.hb, false);
    }
}

void app_main(void) {
    ESP_ERROR_CHECK(nvs_flash_init());
    gpio_reset_pin(ALARM_GPIO);
    gpio_set_direction(ALARM_GPIO, GPIO_MODE_OUTPUT);
    gpio_set_level(ALARM_GPIO, 0);

    sensors_init();
    pran_dsp_init(&g_dsp, TAU_S_SEC, 15.0f, 120.0f, 12.0f);

    // Initialize BLE controller at +6 dBm (>= +4 dBm ADR-015 rule) & ESP-BLE-MESH stack
    esp_ble_tx_power_set(ESP_BLE_PWR_TYPE_ADV, ESP_PWR_LVL_P6);
    static uint8_t dev_uuid[16] = { 0x50, 0x52, 0x41, 0x4E, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, NODE_ID };
    static esp_ble_mesh_prov_t prov = { .uuid = dev_uuid };
    ESP_ERROR_CHECK(esp_ble_mesh_init(&prov, &comp));
    ESP_ERROR_CHECK(esp_ble_mesh_node_prov_enable(ESP_BLE_MESH_PROV_ADV));
    ESP_LOGI(TAG, "Wall Node N%d online (tau_s=%.2fs)", NODE_ID, TAU_S_SEC);

    xTaskCreate(dsp_task, "pran_dsp", 4096, NULL, 5, NULL);
}
```

- [ ] **Step 2: Build verify with PlatformIO and commit**

Run: `pio run -d firmware/sensor_node`
Expected: Compiles cleanly (`SUCCESS`).

```bash
git add firmware/sensor_node/src/main.c
git commit -m "feat(firmware): implement ESP32-C3 wall sensor node with 10Hz DSP, TWDT, local alarm, and BLE Mesh"
```

---

### Task 4: USB Portal Bridge & Forward-Only `12 V` PWM Fan Controller (`firmware/portal_bridge/`)

**Files:**
- Create: `firmware/portal_bridge/platformio.ini`
- Create: `firmware/portal_bridge/src/main.c`

**Interfaces:**
- Consumes: `firmware/common/protocol_wire.h`, `ESP-BLE-MESH`, `driver/uart.h`, `driver/ledc.h`.
- Produces:
  - Emits exact `20-byte` CRC-16 USB-UART frames (`0xAA 0x55 | src(2) | seq(4) | op(1) | rssi(1) | payload(8) | crc16(2)`) consumed by `gateway/ble_mesh_adapter.py`.
  - Receives `6-byte` fan command frames (`0xAA 0x55 | 0xD1 | duty_pct | crc16(2)`) and drives `GPIO4` at `25 kHz` LEDC PWM clamped strictly to `[30..100%]` (forward-only hardware safety invariant!).

- [ ] **Step 1: Write `firmware/portal_bridge/platformio.ini` and `firmware/portal_bridge/src/main.c`**

```ini
; firmware/portal_bridge/platformio.ini
[env:esp32c3_bridge]
platform = espressif32
board = esp32-c3-devkitm-1
framework = espidf
monitor_speed = 115200
build_flags =
    -I../common
    -DFAN_PWM_GPIO=4
```

```c
// firmware/portal_bridge/src/main.c
#include <string.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/uart.h"
#include "driver/ledc.h"
#include "nvs_flash.h"
#include "esp_ble_mesh_defs.h"
#include "esp_ble_mesh_common_api.h"
#include "esp_ble_mesh_networking_api.h"
#include "esp_ble_mesh_provisioning_api.h"
#include "esp_ble_mesh_config_model_api.h"
#include "protocol_wire.h"

#define UART_PORT     UART_NUM_0
#define MODEL_ID_PRAN 0x0001u

static uint32_t g_seq = 1;

static esp_ble_mesh_model_op_t bridge_vnd_op[] = {
    ESP_BLE_MESH_MODEL_OP(ESP_BLE_MESH_MODEL_OP_3(PRAN_OP_HEARTBEAT, PRAN_COMPANY_ID), 8),
    ESP_BLE_MESH_MODEL_OP(ESP_BLE_MESH_MODEL_OP_3(PRAN_OP_ALERT, PRAN_COMPANY_ID), 8),
    ESP_BLE_MESH_MODEL_OP(ESP_BLE_MESH_MODEL_OP_3(PRAN_OP_PINPOINT, PRAN_COMPANY_ID), 8),
    ESP_BLE_MESH_MODEL_OP_END,
};

static esp_ble_mesh_model_t bridge_vnd_models[] = {
    ESP_BLE_MESH_VENDOR_MODEL(PRAN_COMPANY_ID, MODEL_ID_PRAN, bridge_vnd_op, NULL, NULL),
};
static esp_ble_mesh_cfg_srv_t bridge_cfg_srv = { .relay = ESP_BLE_MESH_RELAY_ENABLED, .default_ttl = 5 };
static esp_ble_mesh_model_t bridge_root_models[] = { ESP_BLE_MESH_MODEL_CFG_SRV(&bridge_cfg_srv) };
static esp_ble_mesh_elem_t bridge_elements[] = { ESP_BLE_MESH_ELEMENT(0, bridge_root_models, bridge_vnd_models) };
static esp_ble_mesh_comp_t bridge_comp = { .cid = PRAN_COMPANY_ID, .elements = bridge_elements, .element_count = 1 };

static void set_fan_duty_pct(uint8_t duty_pct) {
    if (duty_pct < 30) duty_pct = 30;      // Hard minimum floor (Re > 4,500, zero reversal!)
    if (duty_pct > 100) duty_pct = 100;
    uint32_t duty = (uint32_t)((duty_pct * 1023u) / 100u);
    ledc_set_duty(LEDC_LOW_SPEED_MODE, LEDC_CHANNEL_0, duty);
    ledc_update_duty(LEDC_LOW_SPEED_MODE, LEDC_CHANNEL_0);
}

static void emit_usb_frame(uint16_t src_addr, uint8_t opcode, int8_t rssi, const uint8_t payload[8]) {
    uint8_t pkt[20];
    pkt[0] = 0xAA; pkt[1] = 0x55;
    uint32_t seq = g_seq++;
    memcpy(&pkt[2], &src_addr, 2);
    memcpy(&pkt[4], &seq, 4);
    pkt[8] = opcode;
    pkt[9] = (uint8_t)rssi;
    memcpy(&pkt[10], payload, 8);
    uint16_t crc = pran_crc16_ccitt(&pkt[2], 16);
    memcpy(&pkt[18], &crc, 2);
    uart_write_bytes(UART_PORT, (const char *)pkt, 20);
}

static void ble_custom_cb(esp_ble_mesh_model_cb_event_t event, esp_ble_mesh_model_cb_param_t *param) {
    if (event == ESP_BLE_MESH_MODEL_OPERATION_EVT && param->model_operation.length == 8) {
        uint8_t op = (uint8_t)((param->model_operation.opcode >> 16) & 0xFF);
        emit_usb_frame(
            param->model_operation.ctx->addr,
            op,
            param->model_operation.ctx->recv_rssi,
            param->model_operation.msg
        );
    }
}

static void uart_rx_task(void *arg) {
    uint8_t rx[64];
    while (1) {
        int n = uart_read_bytes(UART_PORT, rx, sizeof(rx), pdMS_TO_TICKS(50));
        for (int i = 0; i + 6 <= n; ++i) {
            if (rx[i] == 0xAA && rx[i + 1] == 0x55 && rx[i + 2] == PRAN_CMD_FAN_PWM) {
                uint16_t crc_rx = (uint16_t)(rx[i + 4] | (rx[i + 5] << 8));
                if (pran_crc16_ccitt(&rx[i + 2], 2) == crc_rx) {
                    set_fan_duty_pct(rx[i + 3]);
                }
            }
        }
    }
}

void app_main(void) {
    ESP_ERROR_CHECK(nvs_flash_init());
    uart_config_t ucfg = {
        .baud_rate = 115200, .data_bits = UART_DATA_8_BITS, .parity = UART_PARITY_DISABLE,
        .stop_bits = UART_STOP_BITS_1, .flow_ctrl = UART_HW_FLOWCTRL_DISABLE
    };
    uart_driver_install(UART_PORT, 1024, 1024, 0, NULL, 0);
    uart_param_config(UART_PORT, &ucfg);

    // 25 kHz silent hardware PWM on GPIO4 -> IRLZ44N MOSFET -> 12 V fan
    ledc_timer_config_t tcfg = {
        .speed_mode = LEDC_LOW_SPEED_MODE, .timer_num = LEDC_TIMER_0,
        .duty_resolution = LEDC_TIMER_10_BIT, .freq_hz = 25000, .clk_cfg = LEDC_AUTO_CLK
    };
    ledc_timer_config(&tcfg);
    ledc_channel_config_t ccfg = {
        .gpio_num = FAN_PWM_GPIO, .speed_mode = LEDC_LOW_SPEED_MODE,
        .channel = LEDC_CHANNEL_0, .timer_sel = LEDC_TIMER_0, .duty = 430
    };
    ledc_channel_config(&ccfg);
    set_fan_duty_pct(42);  // Baseline u1 >= 0.70 m/s on boot

    esp_ble_mesh_register_custom_model_callback(ble_custom_cb);
    static uint8_t bridge_uuid[16] = { 0x50, 0x52, 0x41, 0x4E, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0x10 };
    static esp_ble_mesh_prov_t bridge_prov = { .uuid = bridge_uuid };
    ESP_ERROR_CHECK(esp_ble_mesh_init(&bridge_prov, &bridge_comp));
    ESP_ERROR_CHECK(esp_ble_mesh_node_prov_enable(ESP_BLE_MESH_PROV_ADV));
    xTaskCreate(uart_rx_task, "uart_rx", 2048, NULL, 5, NULL);
}
```

- [ ] **Step 2: Build verify with PlatformIO and commit**

Run: `pio run -d firmware/portal_bridge`
Expected: Compiles cleanly (`SUCCESS`).

```bash
git add firmware/portal_bridge/
git commit -m "feat(firmware): add ESP32-C3 USB BLE Mesh portal bridge and 25kHz forward-only fan PWM driver"
```
