<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vn8_nfgbu.css';
import '../../css/a/aoe6evbes.css';
import '../../css/r/ro6ryx3lu.css';
import '../../css/v/vvc-0gm3n.css';
import '../../css/a/am7e-zb7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vn8_nfgbu"/><circle class="aoe6evbes"/><path class="ro6ryx3lu"/><line x1="6" x2="6" y1="11" y2="9.5"/><path class="vvc-0gm3n"/><path class="am7e-zb7u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:front-desk-clock" /></template>
