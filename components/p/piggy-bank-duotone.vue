<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jz-x-kbks.css';
import '../../css/g/g-kxtub0i.css';
import '../../css/n/nkze_5bra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jz-x-kbks"/><path class="jz-x-kbks"/><path class="g-kxtub0i"/><path class="nkze_5bra"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:piggy-bank-duotone" /></template>
