<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vdre5g_ef.css';
import '../../css/v/vudw2qj0v.css';
import '../../css/l/lt-fiabpt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vdre5g_ef"/><path class="vdre5g_ef"/><path class="vudw2qj0v"/><path class="lt-fiabpt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-x-duotone" /></template>
