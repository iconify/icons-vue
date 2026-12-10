<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/og7340b-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="og7340b-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-pause-light" /></template>
