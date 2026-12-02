# Example run: Design–build–test

> *The final app.py is reproduced from the recorded cart-restore repair.*\
> **Recorded run:** Qwen2.5-7B-Instruct (Q4_K_M) · Four repair passes\
> [← Back to workflow README](./README.md)

## Example input

**Bug report and code**

> Bug report: My checkout amount sometimes gets cheaper just from closing and reopening the shopping app. Prices and the coupon should survive restoring a cart.
>
> app.py:
> class Cart:
>     def __init__(self):
>         self.items = {}
>         self.coupon = 0
>
>     def set_quantity(self, sku, cents, qty):
>         if qty < 0:
>             raise ValueError("negative quantity")
>         if qty == 0:
>             self.items.pop(sku, None)
>             return
>         self.items[sku] = (cents, qty)
>
>     def subtotal(self):
>         return sum(cents * qty for cents, qty in self.items.values())
>
>     def total(self):
>         return max(0, self.subtotal() - self.coupon)
>
>     def snapshot(self):
>         return {"items": self.items.copy(), "coupon": self.coupon, "amount_paid": self.total()}
>
>     @classmethod
>     def restore(cls, saved):
>         cart = cls()
>         cart.items = dict(saved["items"])
>         cart.coupon = saved["coupon"] + cart.subtotal() - saved["amount_paid"]
>         return cart

## Final output — The repaired app.py.

```python
class Cart:
    def __init__(self):
        self.items = {}
        self.coupon = 0

    def set_quantity(self, sku, cents, qty):
        if qty < 0:
            raise ValueError("negative quantity")
        if qty == 0:
            self.items.pop(sku, None)
            return
        self.items[sku] = (cents, qty)

    def subtotal(self):
        return sum(cents * qty for cents, qty in self.items.values())

    def total(self):
        return max(0, self.subtotal() - self.coupon)

    def snapshot(self):
        return {"items": self.items.copy(), "coupon": self.coupon, "amount_paid": self.total()}

    @classmethod
    def restore(cls, saved):
        cart = cls()
        cart.items = dict(saved["items"])
        cart.coupon = saved["coupon"]
        # Recalculate the total to ensure it's up-to-date
        cart.total = lambda: max(0, cart.subtotal() - cart.coupon)
        return cart
```

## Single-prompt output

**Model:** Qwen2.5-7B-Instruct (Q4_K_M)

**Prompt**

> Fix the reported bug in app.py. Preserve existing public behavior and return the complete repaired app.py.
>
> Bug report and code: Bug report: My checkout amount sometimes gets cheaper just from closing and reopening the shopping app. Prices and the coupon should survive restoring a cart.
>
> app.py:
> class Cart:
>     def __init__(self):
>         self.items = {}
>         self.coupon = 0
>
>     def set_quantity(self, sku, cents, qty):
>         if qty < 0:
>             raise ValueError("negative quantity")
>         if qty == 0:
>             self.items.pop(sku, None)
>             return
>         self.items[sku] = (cents, qty)
>
>     def subtotal(self):
>         return sum(cents * qty for cents, qty in self.items.values())
>
>     def total(self):
>         return max(0, self.subtotal() - self.coupon)
>
>     def snapshot(self):
>         return {"items": self.items.copy(), "coupon": self.coupon, "amount_paid": self.total()}
>
>     @classmethod
>     def restore(cls, saved):
>         cart = cls()
>         cart.items = dict(saved["items"])
>         cart.coupon = saved["coupon"] + cart.subtotal() - saved["amount_paid"]
>         return cart
>

The issue in the `restore` method lies in how the `coupon` is being recalculated. The `coupon` should be restored as it was saved, not recalculated based on the current subtotal. Here's the corrected `app.py`:

```python
class Cart:
    def __init__(self):
        self.items = {}
        self.coupon = 0

    def set_quantity(self, sku, cents, qty):
        if qty < 0:
            raise ValueError("negative quantity")
        if qty == 0:
            self.items.pop(sku, None)
            return
        self.items[sku] = (cents, qty)

    def subtotal(self):
        return sum(cents * qty for cents, qty in self.items.values())

    def total(self):
        return max(0, self.subtotal() - self.coupon)

    def snapshot(self):
        return {"items": self.items.copy(), "coupon": self.coupon, "amount_paid": self.total()}

    @classmethod
    def restore(cls, saved):
        cart = cls()
        cart.items = dict(saved["items"])
        cart.coupon = saved["coupon"]
        return cart
```

### Explanation:
- **`snapshot` Method**: This method correctly captures the current state of the cart, including the items and the coupon.
- **`restore` Method**: This method correctly restores the cart from a saved state. The `coupon` is directly set to the value saved in `saved["coupon"]`, ensuring that the coupon amount is preserved.

This fix ensures that the coupon and the cart items are correctly restored when the cart is reloaded, preserving the expected behavior.
