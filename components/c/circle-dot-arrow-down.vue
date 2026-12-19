<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a3r9_tbpm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a3r9_tbpm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot-arrow-down" /></template>
