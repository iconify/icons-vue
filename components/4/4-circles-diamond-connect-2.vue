<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l3ov25bdw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l3ov25bdw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-diamond-connect-2" /></template>
