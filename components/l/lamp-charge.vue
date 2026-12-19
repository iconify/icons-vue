<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sy5vvlbuu.css';
import '../../css/z/zpqjvyjjs.css';
import '../../css/q/qkrtrqibz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sy5vvlbuu"/><path class="zpqjvyjjs"/><path class="qkrtrqibz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lamp-charge" /></template>
