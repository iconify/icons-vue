<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hxu7-3o8e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="hxu7-3o8e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:klique-dark" /></template>
