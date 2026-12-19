<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cvdxvioxm.css';
import '../../css/l/ltpk4vtrt.css';
import '../../css/n/n-om-ccpu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cvdxvioxm"/><path class="ltpk4vtrt"/><path class="n-om-ccpu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-square-broken" /></template>
