<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ul5sm9_vv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ul5sm9_vv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:coffee-cup-takeaway-bold" /></template>
