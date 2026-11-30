<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hlr4q8bwe.css';
import '../../css/e/etx0n8bnk.css';
import '../../css/h/hl41igbbo.css';
import '../../css/l/l0kkv4bte.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hlr4q8bwe"/><path class="etx0n8bnk"/><path class="hl41igbbo"/><path class="l0kkv4bte"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-up-right-duotone" /></template>
