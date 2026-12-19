<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpnt84ecp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpnt84ecp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-dashed-circle" /></template>
