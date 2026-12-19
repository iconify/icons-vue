<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/aazffkb2f.css';
import '../../css/e/evd_udn_h.css';
import '../../css/b/bz_gadczn.css';
import '../../css/d/d7a-c2bem.css';
import '../../css/e/ej1jpccvk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="aazffkb2f"/><path class="evd_udn_h"/><path class="bz_gadczn"/><path class="d7a-c2bem"/><path class="ej1jpccvk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:timer-pause" /></template>
