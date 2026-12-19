<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xb0ojab6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xb0ojab6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:forbidden-2-bold" /></template>
