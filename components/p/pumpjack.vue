<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wh4ylm5sw.css';
import '../../css/y/yuyo1vj1l.css';
import '../../css/k/kwaigm8ti.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wh4ylm5sw"/><line x1="7" x2="18" y1="9" y2="9"/><path class="yuyo1vj1l"/><line x1="5.5" x2="5.5" y1="12" y2="20.5"/><line x1="18" x2="18" y1="9" y2="13.75"/><circle class="kwaigm8ti"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pumpjack" /></template>
