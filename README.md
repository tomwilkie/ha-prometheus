# Prometheus for Home Assistant

[![CI](https://github.com/tomwilkie/ha-prometheus/actions/workflows/ci.yml/badge.svg)](https://github.com/tomwilkie/ha-prometheus/actions/workflows/ci.yml) [![Coverage](https://codecov.io/gh/tomwilkie/ha-prometheus/graph/badge.svg)](https://codecov.io/gh/tomwilkie/ha-prometheus)

A fork of Home Assistant's built-in [Prometheus integration](https://www.home-assistant.io/integrations/prometheus/),
packaged as a custom integration, to carry changes before core releases them. It keeps the
built-in integration's git history, configuration and metrics, and adds the following metrics:

| Metric | Labels | Value |
|---|---|---|
| `homeassistant_input_select_state` | `state`, one series per option | `1` for the selected option, `0` for the others |
| `homeassistant_select_state` | `state`, one series per option | `1` for the selected option, `0` for the others |

These follow the built-in integration's rule for enums, the same shape as
`homeassistant_alarm_control_panel_state`.

## Install

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tomwilkie&repository=ha-prometheus&category=integration)

1. In HACS, open the menu, choose **Custom repositories**, and add
   `https://github.com/tomwilkie/ha-prometheus` with the type **Integration**.
2. Install **Prometheus** from HACS and restart Home Assistant.

The custom integration has the built-in integration's domain, `prometheus`, so Home Assistant
loads it in place of the built-in one, and your existing `prometheus:` configuration in
`configuration.yaml` keeps working. Home Assistant logs a warning at startup that a custom
integration replaces a built-in one. To go back, remove it from HACS and restart.

## Configure

Configuration is the same as the built-in integration's. See the
[Prometheus integration documentation](https://www.home-assistant.io/integrations/prometheus/).
