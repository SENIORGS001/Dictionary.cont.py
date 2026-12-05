# Dictionary.cont.py
import json
import os
import tkinter as tk
from tkinter import ttk, messagebox

# Nigerian language dictionary
languages = {
    "Hausa": {
        "Hello": "Sannu",
        "Water": "Ruwa",
        "Food": "Abinci",
        "House": "Gida",
        "Money": "Kudi"
    },

    "Yoruba": {
        "Hello": "Bawo",
        "Water": "Omi",
        "Food": "Ounje",
        "House": "Ile",
        "Money": "Owo"
    },

    "Igbo": {
        "Hello": "Ndewo",
        "Water": "Mmiri",
        "Food": "Nri",
        "House": "Ulo",
        "Money": "Ego"
    },

    "Tiv": {
        "Hello": "M sugh",
        "Water": "Mngu"
    },

    "Efik": {
        "Hello": "M̀mọ́",
        "Water": "Mmɔñ"
    }
}