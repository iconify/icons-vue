<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m3l-_jljr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m3l-_jljr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:picture-in-picture-simple" /></template>
