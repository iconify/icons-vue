<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oz07bp22l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="oz07bp22l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:eaved-gabled-building-with-chimney-in-waters" /></template>
