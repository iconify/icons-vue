<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gqsl1dt8p.css';
import '../../css/v/vbclo2b2a.css';
import '../../css/n/nevnwm4_g.css';
import '../../css/s/s4je3_bof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gqsl1dt8p"/><path class="vbclo2b2a"/><path class="nevnwm4_g"/><path class="s4je3_bof"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:wallet-check" /></template>
