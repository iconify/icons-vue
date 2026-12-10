<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/whir0nssk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="whir0nssk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-check-bold" /></template>
