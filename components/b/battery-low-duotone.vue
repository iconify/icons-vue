<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rsxfj4bau.css';
import '../../css/m/mhemkvj0k.css';
import '../../css/n/n8t3zdbje.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rsxfj4bau"/><path class="mhemkvj0k"/><path class="n8t3zdbje"/><path class="rsxfj4bau"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:battery-low-duotone" /></template>
