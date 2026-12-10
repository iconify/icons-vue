<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oh419-byt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="oh419-byt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bookmark-simple-x-thin" /></template>
