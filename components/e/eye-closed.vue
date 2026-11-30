<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nts4s5l5t.css';
import '../../css/k/klwgbhd9b.css';
import '../../css/z/zryiiz-7b.css';
import '../../css/l/lyta_w31h.css';
import '../../css/m/m9o-uac_o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nts4s5l5t"/><path class="klwgbhd9b"/><path class="zryiiz-7b"/><path class="lyta_w31h"/><path class="m9o-uac_o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:eye-closed" /></template>
