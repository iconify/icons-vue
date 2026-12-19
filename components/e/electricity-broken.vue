<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rswht_h5r.css';
import '../../css/d/dznc_wluh.css';
import '../../css/j/jvzejtoax.css';
import '../../css/z/zlynojbwo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rswht_h5r"/><path class="dznc_wluh"/><path class="jvzejtoax"/><path class="zlynojbwo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:electricity-broken" /></template>
