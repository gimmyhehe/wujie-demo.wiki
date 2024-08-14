```
      if (this.popperJS) {
        this.popperJS.destroy()
        this.popperJS = null
      }
      if (this.visible) {
        this.$nextTick(() => {
          const { targetElemParentTr, id } = this.filterStore
          const reference = targetElemParentTr && targetElemParentTr.querySelector(`svg.tiny-grid-filter__btn.${id}`)
          const popper = this.$el

          popper.style.zIndex = PopupManager.nextZIndex()

          this.popperJS = new PopperJS(reference, popper, {
            placement: 'bottom-end',
            gpuAcceleration: false
          })
          popper.style.display = 'block'
        })
      }
```