<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw1dnsbaa.css';
import '../../css/c/cz71o7b5m.css';
import '../../css/w/wa_tvrb_t.css';
import '../../css/t/tnw7h1bra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw1dnsbaa"/><path class="cz71o7b5m"/><path class="wa_tvrb_t"/><path class="tnw7h1bra"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:level-broken" /></template>
