<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/afw2i__ol.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="afw2i__ol"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:unicycle-and-tag" /></template>
