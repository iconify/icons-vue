<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn62y5hcw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xn62y5hcw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-double-down" /></template>
