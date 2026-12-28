<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w6-o_eqpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="w6-o_eqpi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:phone-right-beside-paper-outline-with-justified-text" /></template>
