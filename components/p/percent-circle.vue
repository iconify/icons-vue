<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vd4cu32sh.css';
import '../../css/b/btfg0oi0n.css';
import '../../css/a/adxa4pbcn.css';
import '../../css/a/a7x30-bpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vd4cu32sh"/><path class="btfg0oi0n"/><path class="adxa4pbcn"/><path class="a7x30-bpi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:percent-circle" /></template>
