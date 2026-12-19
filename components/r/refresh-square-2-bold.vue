<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qxbcu0sau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qxbcu0sau"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-square-2-bold" /></template>
