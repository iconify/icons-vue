<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/ddsias4-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ddsias4-x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:sobbing-face-in-circle-outline" /></template>
