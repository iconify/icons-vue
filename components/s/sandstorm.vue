<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bspkb_b-j.css';
import '../../css/m/mcntnsfza.css';
import '../../css/s/slej1hkib.css';
import '../../css/b/b97ji25bg.css';
import '../../css/s/s4tmqub-d.css';
import '../../css/h/he_g3lb6k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bspkb_b-j"/><line x1="6.5" x2="18" y1="11.75" y2="11.75"/><path class="mcntnsfza"/><circle class="slej1hkib"/><circle class="b97ji25bg"/><circle class="s4tmqub-d"/><circle class="he_g3lb6k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sandstorm" /></template>
