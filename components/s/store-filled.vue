<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h8iqrm1xa.css';
import '../../css/i/i9srlfber.css';
import '../../css/u/ukv68377l.css';
import '../../css/e/ein4b3bvy.css';
import '../../css/h/h5z3brl0k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h8iqrm1xa"/><path class="i9srlfber"/><path class="ukv68377l"/><path class="ein4b3bvy"/><path class="h5z3brl0k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:store-filled" /></template>
