<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gjbbt6byx.css';
import '../../css/s/sfqqejbzg.css';
import '../../css/c/ciz_jybrh.css';
import '../../css/j/jm23gtdgm.css';
import '../../css/w/w55uj42bn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gjbbt6byx"/><path class="sfqqejbzg"/><path class="ciz_jybrh"/><path class="jm23gtdgm"/><path class="w55uj42bn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hamburger-duotone" /></template>
