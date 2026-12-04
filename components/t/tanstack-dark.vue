<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b94z-ac5k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":64.04,"height":83.84};
const content = `<path class="b94z-ac5k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:tanstack-dark" /></template>
