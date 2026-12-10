<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/he3g3_b3v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="he3g3_b3v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-plus-bold" /></template>
