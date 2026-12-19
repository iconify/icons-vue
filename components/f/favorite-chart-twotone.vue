<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b-2g2_bvn.css';
import '../../css/q/qel-iponp.css';
import '../../css/f/fb9ce3zxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b-2g2_bvn"/><path class="qel-iponp"/><path class="fb9ce3zxw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:favorite-chart-twotone" /></template>
