<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/ssy3y7bqd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ssy3y7bqd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:sewage-pipe-cross-section" /></template>
