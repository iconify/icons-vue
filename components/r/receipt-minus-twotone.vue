<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zggie-bju.css';
import '../../css/d/dn92mx0kl.css';
import '../../css/s/sqc9a_bzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zggie-bju"/><path class="dn92mx0kl"/><path class="sqc9a_bzr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-minus-twotone" /></template>
