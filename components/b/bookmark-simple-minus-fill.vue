<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mhw0vlbsh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="mhw0vlbsh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bookmark-simple-minus-fill" /></template>
