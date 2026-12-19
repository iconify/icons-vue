<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j8cx9ebss.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j8cx9ebss"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:nebulas-nas-bold" /></template>
