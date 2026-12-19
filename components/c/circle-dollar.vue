<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yef396bim.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yef396bim"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dollar" /></template>
