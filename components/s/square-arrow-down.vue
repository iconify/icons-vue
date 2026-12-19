<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sqyfsub1x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sqyfsub1x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-down" /></template>
