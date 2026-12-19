<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rt-jdzbwg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rt-jdzbwg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-arrow-down" /></template>
