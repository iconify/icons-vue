<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/issidgbdg.css';
import '../../css/e/ezmjzob8d.css';
import '../../css/i/iq7c02bsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="issidgbdg"/><path class="ezmjzob8d"/><circle class="iq7c02bsp"/><line x1="9" x2="15" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:authenticator" /></template>
