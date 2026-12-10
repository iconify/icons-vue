<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eeksq5bvl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="eeksq5bvl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:envelope-plus-light" /></template>
