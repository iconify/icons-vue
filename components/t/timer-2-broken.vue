<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/evd_udn_h.css';
import '../../css/b/bz_gadczn.css';
import '../../css/j/jge6y-rmh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="evd_udn_h"/><path class="bz_gadczn"/><path class="jge6y-rmh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:timer-2-broken" /></template>
