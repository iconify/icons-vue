<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vizirhc_r.css';
import '../../css/f/f8yvg6fch.css';
import '../../css/z/zaosl5byf.css';
import '../../css/v/ve62vjbei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="vizirhc_r"/><path class="f8yvg6fch"/><path class="zaosl5byf"/><path class="ve62vjbei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ae-1x1" /></template>
