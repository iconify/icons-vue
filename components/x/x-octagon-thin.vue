<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j76-udbox.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="j76-udbox"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:x-octagon-thin" /></template>
