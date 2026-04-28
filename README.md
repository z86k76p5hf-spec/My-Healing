import streamlit as st

# App အပြင်အဆင်
st.set_page_config(page_title="Healing Hands Myanmar", page_icon="🧘", layout="centered")

# ပိုလှပအောင် CSS နဲ့ ပြင်ဆင်ခြင်း
st.markdown("""
    <style>
    .stApp {
        background-color: #fdfaf6;
    }
    .main-title {
        color: #4a7c59;
        text-align: center;
        font-family: 'Pyidaungsu', sans-serif;
    }
    .stButton>button {
        background-color: #4a7c59;
        color: white;
        border-radius: 10px;
        height: 3em;
        width: 100%;
    }
    </style>
    """, unsafe_allow_html=True)

st.markdown("<h1 class='main-title'>🌿 Healing Hands Myanmar</h1>", unsafe_allow_html=True)
st.write("---")

st.subheader("မင်္ဂလာပါ။ ဒီနေ့ သင့်စိတ်အခြေအနေလေး ဘယ်လိုရှိလဲ?")

# ၁။ စိတ်ခံစားချက် ရွေးချယ်မှု (Visual Mood Picker)
mood = st.select_slider(
    "သင့်ရဲ့ ခံစားချက်ကို ရွေးချယ်ပါ",
    options=["အရမ်းပင်ပန်းတယ်", "စိတ်ညစ်တယ်", "ပုံမှန်ပါပဲ", "စိတ်သက်သာရာရတယ်", "အရမ်းပျော်တယ်"]
)

# ၂။ ရွေးချယ်စရာ အမျိုးအစား
category = st.selectbox(
    "ဘာအကြောင်းအရာကို ဆွေးနွေးချင်တာလဲ?",
    ["မိသားစုရေးရာ", "အချစ်ရေး / လူမှုရေး", "အလုပ်ခွင် / ပညာရေး", "ကိုယ့်ကိုယ်ကိုယ် ယုံကြည်မှု", "အထွေထွေ"]
)

# ၃။ ရင်ဖွင့်စာ
message = st.text_area("သင့်ရင်ထဲက အကြောင်းအရာတွေကို ဒီမှာ စိတ်ကြိုက်ရေးနိုင်ပါတယ်...", height=200)

# ၄။ ဆက်သွယ်ရန်
contact = st.text_input("ပြန်လည်ဆက်သွယ်ပေးစေလိုတဲ့ Facebook Link သို့မဟုတ် ID (မဖြည့်လည်းရပါတယ်)")

# ပေးပို့ရန် ခလုတ်
if st.button("ရင်ဖွင့်စာ ပေးပို့မည်"):
    if message:
        st.success("ကျေးဇူးတင်ပါတယ်။ သင့်ရဲ့ ရင်ဖွင့်ချက်ကို လက်ခံရရှိပါပြီ။ စိတ်ကိုအေးအေးထားပါဦးနော်။")
        # မှတ်ချက် - ဒီနေရာမှာ အချက်အလက်တွေကို Email ပို့တာမျိုး ဒါမှမဟုတ် Database ထဲသိမ်းတာမျိုး ထပ်လုပ်လို့ရပါတယ်။
    else:
        st.error("ရင်ဖွင့်စာလေး အရင်ရေးပေးပါဦး။")

st.markdown("---")
st.caption("Counseling & Healing Service - စိတ်ချလက်ချ ရင်ဖွင့်လိုက်ပါ")
