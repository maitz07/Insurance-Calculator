import streamlit as st

st.title("Insurance Policy Payout Calculator")

st.write("Enter policy details to calculate maturity amount")

# User inputs
sum_assured = st.number_input(
    "Enter Sum Assured (₹)",
    min_value=0.0,
    step=1000.0
)

policy_term = st.number_input(
    "Enter Policy Term (Years)",
    min_value=1,
    step=1
)

annual_bonus_rate = st.number_input(
    "Enter Annual Bonus Rate (%)",
    min_value=0.0,
    step=0.1
)

# Calculate on button click
if st.button("Calculate Payout"):
    annual_bonus = sum_assured * (annual_bonus_rate / 100)
    total_bonus = annual_bonus * policy_term
    maturity_amount = sum_assured + total_bonus

    st.subheader("📄 Policy Payout Details")
    st.write(f"**Sum Assured:** ₹{sum_assured:,.2f}")
    st.write(f"**Total Bonus:** ₹{total_bonus:,.2f}")
    st.write(f"**Maturity Amount:** ₹{maturity_amount:,.2f}")
# Insurance-Calculator
