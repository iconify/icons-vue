<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/res5u2brc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="res5u2brc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:conifer-tree-and-tag" /></template>
