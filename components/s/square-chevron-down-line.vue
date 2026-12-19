<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dr3w-qlto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dr3w-qlto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-down-line" /></template>
