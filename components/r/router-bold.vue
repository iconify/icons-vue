<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jmhorrzvl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="jmhorrzvl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:router-bold" /></template>
