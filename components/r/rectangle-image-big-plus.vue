<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_r0g-x8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o_r0g-x8x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-big-plus" /></template>
