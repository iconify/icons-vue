<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bcd5236jl.css';
import '../../css/a/awmrfnb1w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="bcd5236jl"/><path class="awmrfnb1w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:vn-4x3" /></template>
