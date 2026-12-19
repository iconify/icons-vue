<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kgboqa7fa.css';
import '../../css/m/mmcf9bcmp.css';
import '../../css/l/lxzgs7e4n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kgboqa7fa"/><path class="mmcf9bcmp"/><path class="lxzgs7e4n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:creative-commons" /></template>
