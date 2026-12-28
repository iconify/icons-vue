<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tneecbbjt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="tneecbbjt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:phone-right-beside-paper-with-justified-text" /></template>
