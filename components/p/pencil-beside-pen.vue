<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y7as_jc5c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="y7as_jc5c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pencil-beside-pen" /></template>
