<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jotp2ebfi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jotp2ebfi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:image-registry" /></template>
