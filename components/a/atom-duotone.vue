<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ulvfk_bsb.css';
import '../../css/c/c9w9evh0k.css';
import '../../css/c/cxjf4bc6z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ulvfk_bsb"/><path class="c9w9evh0k"/><path class="cxjf4bc6z"/><path class="ulvfk_bsb"/><path class="c9w9evh0k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:atom-duotone" /></template>
