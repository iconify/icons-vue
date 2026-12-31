<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bc1fd0lxe.css';
import '../../css/m/mm_wv7bbg.css';
import '../../css/w/wcksjbkxl.css';
import '../../css/f/f15t5tvac.css';
import '../../css/v/vx04aabqh.css';
import '../../css/d/dh7h0lb8n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<mask id="SVGqdEcMdXs"><circle class="bc1fd0lxe"/></mask><g mask="url(#SVGqdEcMdXs)"><path class="mm_wv7bbg"/><path class="wcksjbkxl"/><path class="f15t5tvac"/><path class="vx04aabqh"/><path class="dh7h0lb8n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="circle-flags:osce" /></template>
