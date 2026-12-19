<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hxal45klr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hxal45klr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:copy" /></template>
