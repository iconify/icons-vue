<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i_idf1w9j.css';
import '../../css/f/fg5weab1u.css';
import '../../css/v/vsj1x5b_z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i_idf1w9j"/><path class="fg5weab1u"/><path class="vsj1x5b_z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:align-right" /></template>
