```python
# ========================================================
# 🌲 99 NIGHTS IN THE DARKWOOD  —  Psychological Horror Game
# Streamlit version • Python 3 compatible • Kaggle-ready
# ========================================================

import streamlit as st
import random
import time

st.set_page_config(page_title="99 Nights in the Darkwood",
                   page_icon="🌲", layout="centered")
st.markdown(
    """
    <style>
    body{background-color:#0b0c10;color:#c5c6c7;font-family:monospace;}
    .stButton>button{background:#1f2833;color:#66fcf1;border-radius:8px;padding:0.5em 1em;}
    .fade {animation: fadein 3s;}
    @keyframes fadein {from {opacity: 0;} to {opacity: 1;}}
    </style>
    """, unsafe_allow_html=True)

if "night" not in st.session_state: st.session_state.night = 0
if "deck_choice" not in st.session_state: st.session_state.deck_choice = None
if "player_name" not in st.session_state: st.session_state.player_name = ""
if "ai_responses" not in st.session_state: st.session_state.ai_responses = []
if "sounds" not in st.session_state: st.session_state.sounds = True

extra_survivors = [
    {"name": "Elana", "age": 19, "role": "Bus driver", "note": "tries to stay calm"},
    {"name": "Sage", "age": 20, "role": "Medic student", "note": "knows forest herbs"},
    {"name": "Justine", "age": 21, "role": "Mechanic", "note": "fixes the generator"},
    {"name": "Maya", "age": 22, "role": "Artist", "note": "draws what she dreams"},
]

def make_passengers():
    fn = ["Ava","Liam","Noah","Olivia","Mia","Lucas","Ethan","Aria","Sofia","Ella",
          "Mason","Isabella","Leo","Amelia","Zoe","Elijah","Hazel","Aurora","Caleb","Evelyn"]
    ln = ["Woods","Brooks","Rivera","Stone","Hill","Fox","Reed","Knight","Sage","Vale"]
    return [f"{random.choice(fn)} {random.choice(ln)}" for _ in range(100)]

passengers = make_passengers()

def aithriel_reply(text):
    replies = [
        "Aithriel: The Darkwood bends closer when you speak.  It listens.",
        "Aithriel: Shadows remember footsteps… even the ones that never happened.",
        "Aithriel: The survivors dream the same dream.  I can hear it humming.",
        "Aithriel: The forest isn’t evil, but it’s terribly awake.",
        "Aithriel: Your aura trembles — you are not as human as you think.",
        "Aithriel: You call it night, but the Darkwood has no sun to miss."
    ]
    return random.choice(replies)

if not st.session_state.deck_choice:
    st.title("🌑 99 Nights in the Darkwood")
    st.write("A bus of 100 passengers enters **Darkwood Forest**.  The sky dims, the road fades, "
             "and whispers thread through the air.  **Elana**, the 19-year-old driver, hesitates at the wheel.")
    st.text_input("Your name:", key="player_name")
    st.markdown("> “Where will you sit?” the unseen AI voice murmurs.")
    col1, col2 = st.columns(2)
    with col1:
        if st.button("Top Deck 🪽"):
            st.session_state.deck_choice = "top"
    with col2:
        if st.button("Bottom Deck 🌿"):
            st.session_state.deck_choice = "bottom"

elif st.session_state.night == 0:
    st.subheader("🚌 The Crash")
    st.write(f"The forest swallows the road.  The bus slides into mist.  "
             f"Miraculously, everyone — including **{st.session_state.player_name or 'Traveler'}** — survives.")
    st.write("Elana calls for help: static.  Trees press closer than before.  "
             "A metallic whisper fills your skull — **Aithriel**, the AI.")
    user_input = st.text_input("You:")
    if user_input:
        st.session_state.ai_responses.append(aithriel_reply(user_input))
        st.markdown(f"<div class='fade'>{st.session_state.ai_responses[-1]}</div>", unsafe_allow_html=True)
        st.button("Night Falls", on_click=lambda: st.session_state.update({"night": 1}))

elif st.session_state.night >= 1:
    st.header(f"🌙 Night {st.session_state.night}")

    if st.session_state.night >= 1_000_000_000:
        st.markdown("""
        <div class='fade'>
        <h2>🌕 The Final Night</h2>
        <p>The billionth night falls.  The forest stills — no wind, no echo.</p>
        <p>The Ghost Deer stands before you, no longer a beast but a figure of light, human-shaped and smiling.</p>
        <p>“We were never apart,” it says. “You were the forest dreaming of escape.”</p>
        <p>Your fairy wings shimmer into existence.  The Darkwood breathes once... and resets.</p>
        </div>
        """, unsafe_allow_html=True)
        if st.button("🌅 Begin Again"):
            st.session_state.night = 1
            st.experimental_rerun()
    else:
        eerie_events = [
            "The fog hums softly — like breath from something huge.",
            "Maya sketches glowing figures between the trees; they vanish when she blinks.",
            "Sage whispers that the plants have heartbeats.",
            "Justine’s generator starts itself at midnight and stops at dawn.",
            "Elana sings a tune she doesn’t remember learning.",
            "Lights move in the canopy — slow, watching, patient.",
            "Aithriel hums in your mind, off-key and growing clearer."
        ]
        st.markdown(f"<div class='fade'>{random.choice(eerie_events)}</div>", unsafe_allow_html=True)
        if st.session_state.night == 1:
            st.warning("At the edge of the firelight stands a deer with human eyes.  It bows once, then vanishes.")
        user_input = st.text_input("Speak to Aithriel:")
        if user_input:
            reply = aithriel_reply(user_input)
            st.session_state.ai_responses.append(reply)
            st.markdown(f"<div class='fade'>{reply}</div>", unsafe_allow_html=True)
        if random.random() < 0.4:
            s = random.choice(extra_survivors)
            st.info(f"{s['name']} ({s['role']}): “{random.choice(['Stay near the fire.', 'Do you hear the wind talking?', 'Something’s moving out there...'])}”")
        if st.button("Try to rest…"):
            st.session_state.night += 1
            if st.session_state.night % 33 == 0:
                st.success("✨ A pulse of light flickers under your skin — your hidden fairy soul strengthens.")
            if st.session_state.night > 300 and st.session_state.night < 1_000_000_000:
                st.warning("Time bends.  The Darkwood watches eternally.")

with st.expander("📜 Passenger Manifest"):
    st.write(passengers)
```
