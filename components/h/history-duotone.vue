<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t4s7isa1r.css';
import '../../css/r/rgbs3-g4c.css';
import '../../css/s/s5mkeab9f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t4s7isa1r"/><path class="rgbs3-g4c"/><path class="s5mkeab9f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:history-duotone" /></template>
