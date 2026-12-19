<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwx1jlblj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwx1jlblj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot-cross-line" /></template>
