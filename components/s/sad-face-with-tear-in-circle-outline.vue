<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n8bhnrggr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="n8bhnrggr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:sad-face-with-tear-in-circle-outline" /></template>
