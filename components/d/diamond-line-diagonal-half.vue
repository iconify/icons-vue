<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o7cfgtbsj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o7cfgtbsj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-line-diagonal-half" /></template>
