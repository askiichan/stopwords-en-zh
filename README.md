# Stopwords: EN | 简体中文 | 繁體中文

```
                 /\_/\  
                ( o.o ) 
```

A simple collection of stopwords for English, Simplified Chinese, and Traditional Chinese.

One file (`stopwords.txt`), 3000+ words, ready to use.

## Usage

```python
# Load it
with open('stopwords.txt', 'r', encoding='utf-8') as f:
    stopwords = set(line.strip() for line in f)

# Use it
clean_words = [word for word in text.split() if word not in stopwords]
```

That's it.

---

**Enjoy it!** 🐾
