<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z5-esbchj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z5-esbchj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-minus" /></template>
