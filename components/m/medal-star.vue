<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/blnhj-b_e.css';
import '../../css/b/by6kz5_si.css';
import '../../css/c/c_nl65ghi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="blnhj-b_e"/><path class="by6kz5_si"/><path class="c_nl65ghi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:medal-star" /></template>
