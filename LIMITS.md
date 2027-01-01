# Limits

## legacy-capacities
- Value: 64, 256, 128
- Why: The original Schema, Inputs and Settings contain fixed arrays, and the original API limits keys to 128 characters and text or source names to 256 characters. These limits preserve the existing interface. Caller-owned states use supplied arrays and do not impose these length ceilings.
- At the limit: A full legacy collection or overlong legacy key or text is InvalidInput. Caller-owned collection exhaustion is also InvalidInput and does not insert an entry.

## integer-representation
- Value: 922337203685477580, 9223372036854775807, 10, 7, 8
- Why: A signed 64-bit INTEGER must represent raw decimal values. Parsing accumulates negatively in base 10 and checks the threshold negative 922337203685477580 and the last digit, allowing the minimum value without overflow; the listed magnitude is positive.
- At the limit: The signed endpoints are accepted, and a value outside that range returns Range without replacing settings.
