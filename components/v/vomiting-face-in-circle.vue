<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wue9mrvuf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="wue9mrvuf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:vomiting-face-in-circle" /></template>
