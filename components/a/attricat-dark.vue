<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fp7z5_byj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="fp7z5_byj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:attricat-dark" /></template>
