<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wab6jfbfx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="wab6jfbfx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-user-thin" /></template>
