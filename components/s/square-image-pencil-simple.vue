<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bb2jjz_io.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bb2jjz_io"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image-pencil-simple" /></template>
