<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r74nz77gr.css';
import '../../css/x/xs6bxfxeu.css';
import '../../css/e/eumd3nxmm.css';
import '../../css/j/jqwypxbou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="r74nz77gr"/><rect class="xs6bxfxeu"/><line x1="6.5" x2="14" y1="10" y2="10"/><line x1="9" x2="9" y1="10" y2="7.75"/><line x1="11.5" x2="11.5" y1="10" y2="7.75"/><line x1="9" x2="9" y1="14.75" y2="12.5"/><line x1="11.5" x2="11.5" y1="14.75" y2="12.5"/><line x1="17" x2="17" y1="5.75" y2="7.75"/><circle class="eumd3nxmm"/><rect class="jqwypxbou"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:vending-machine" /></template>
