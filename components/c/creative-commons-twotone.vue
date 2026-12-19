<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kgboqa7fa.css';
import '../../css/l/l9cmlybfp.css';
import '../../css/s/spzkyijxm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kgboqa7fa"/><path class="l9cmlybfp"/><path class="spzkyijxm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:creative-commons-twotone" /></template>
