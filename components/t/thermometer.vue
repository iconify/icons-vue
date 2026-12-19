<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jct5twy-j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jct5twy-j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:thermometer" /></template>
