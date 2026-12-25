# 2026-12-11: latch push from the HOME pose (`Tomra-Latch-Push`)

All runs: 4096 envs on one NVIDIA L4. No door-open run exists yet.
Reward values below are mjlab's `Episode_Reward/*`: weighted, averaged over the episode, so the maximum is the weight.

## Runs

| Run | Where | Code | Setup | Result |
|---|---|---|---|---|
| A | wandb `svaichu/disassembly/s5dcrs21` | `c9e4075` | reset at IK pose next to the latch, absolute joint actions | unlocks, by slamming |
| B | wandb `svaichu/disassembly/boae5cbx` | `beda72c` + HOME pose edit | reset at `HOME_QPOS`, absolute joint actions | never approaches |
| C | wandb `svaichu/disassembly/2026-12-11-12-38-49` | later committed as `4e3edbf` | HOME, new actions and rewards, heavy impact penalties | hovers, never pushes (stopped at ~570 it.) |
| D | wandb `svaichu/disassembly/2026-12-11-13-01-15` | `4e3edbf` + overrides | as C, light impact penalties | unlocks, still slams |

C and D were logged with TensorBoard and uploaded afterwards with `tb_to_wandb.py` (checkpoints, params and a `-logs`
artifact). So was a 5-iteration smoke test, `2026-12-11-12-38-13`. C's console log was overwritten by D's.

### A: success by impact
Replay of `model_1400.pt`, 256 envs:
- 219/256 unlocked, median 10 control steps (0.2 s).
- Peak finger force on the latch: median 963 N, p90 1956 N (penalty threshold 40 N).
- 37/256 episodes ended in an arm collision.

### B: no gradient
- TCP starts 1.27 m from the push point. `1 - tanh(d / 0.1)` and its slope are effectively zero there.
- `align_ee` paid regardless of distance: 0.499 of 0.5, total reward flat at 3.99.
- Actions were `0.15 * a` rad around the reset pose; the base joint needs ~1.9 rad (`a` of about 13).

### C: penalty blocked exploration
At iteration ~565: fine reach 0.52 (about 5 cm away), latch progress 0, action std down to 0.16.

### D: light penalties
`handle_force` -2.0 → -0.1 and `latch_speed` -0.5 → -0.1. Nothing else differs from C.

| Iteration | 100 | 200 | 315 | 735 | 1499 |
|---|---|---|---|---|---|
| latch_progress (max 4) | 0.12 | 3.10 | 3.37 | 3.80 | 3.84 |
| latch_unlocked (max 4) | 0.00 | 2.15 | 3.18 | 3.77 | 3.82 |
| mean reward | 13.7 | 48.5 | 59.3 | 75.9 | 76.9 |

Reproduce:

```bash
uv run python train.py Tomra-Latch-Push --env.scene.num-envs 4096 \
  --env.rewards.handle-force.weight -0.1 --env.rewards.latch-speed.weight -0.1 \
  --agent.max-iterations 1500
```

### D replay (`model_700.pt`, 256 envs, deterministic policy, training randomization on)
- 256/256 unlocked, median 23 control steps (0.46 s), no arm collisions.
- **Still slams the latch:** peak finger force median 4417 N, p90 5873 N; latch speed up to 38.5 rad/s.
- Force here is the peak over every physics step. A's 963 N was sampled once per control step, so don't compare them.

## Learnings

1. **Check the reach kernel at the reset distance.** If `tanh(d / std)` is saturated there, nothing leads the arm in.
2. **Gate orientation rewards by proximity**, or standing still is a paying strategy.
3. **Match the action space to the distance.** From a far reset pose, use relative joint targets (`q + 0.1 * a`).
4. **A strong force penalty from the start stops the policy touching anything** (C vs D, one seed each).
   Introduce it after the task is learned.
5. **A latch without a return spring rewards slapping**: once open it stays open, and the unlock bonus keeps paying.
6. **Total reward and episode averages hide failures.** B's reward looked converged; a brief force spike barely
   shows in `handle_force`. Replay checkpoints and measure unlock rate and peak force.

## Open

- [ ] Stop the slamming before any real-robot use: -0.1 penalties are far too weak.
- [ ] `env_cfg.py` still has the heavy weights (-2.0, -0.5). Set the light ones, then ramp them up with a curriculum.
- [ ] Domain randomization lacks machine/latch pose error, contact friction, masses, actuator gains and control delay.
- [ ] Door-open task (from reading the code, not trained): `reach_push_point` stays on after unlock and competes with
      `reach_grasp_point`; `align_ee` keeps the push orientation; `door_stages` is not gated on the unlock but
      `door_progress` is.
