<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s-pshgn3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="s-pshgn3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-check-thin" /></template>
