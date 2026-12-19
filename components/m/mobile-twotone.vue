<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l5iyl4vbg.css';
import '../../css/r/r3bevo57y.css';
import '../../css/z/zxtcxrh8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l5iyl4vbg"/><path class="r3bevo57y"/><path class="zxtcxrh8k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mobile-twotone" /></template>
