<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z1_dap4sr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="z1_dap4sr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:fetus-in-circle-outline" /></template>
