<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rmk0dnbgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="rmk0dnbgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-pencil-thin" /></template>
