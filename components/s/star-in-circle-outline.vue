<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rgsjx9bwq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="rgsjx9bwq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:star-in-circle-outline" /></template>
