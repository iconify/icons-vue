<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kl6yonbzk.css';
import '../../css/g/gp_6r3pkm.css';
import '../../css/z/zp-qg9bpj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kl6yonbzk"/><path class="gp_6r3pkm"/><path class="zp-qg9bpj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:forward-item-broken" /></template>
