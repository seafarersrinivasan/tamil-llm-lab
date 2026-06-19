June 19, 2026: Created GitHub, Kaggle, and Colab accounts. Ran the 4-line PyTorch check. Both Kaggle and Colab printed True for Tesla T4. GPUs are live. 
  import torch
  print(torch.cuda.is_available())        # This must print True
  print(torch.cuda.get_device_name(0))    # e.g., Tesla T4 / P100
  print(torch.__version__)
