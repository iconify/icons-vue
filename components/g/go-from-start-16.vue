<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aaga4_c5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="aaga4_c5d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:go-from-start-16" /></template>
