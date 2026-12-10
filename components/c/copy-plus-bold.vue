<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x962x8b2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="x962x8b2n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:copy-plus-bold" /></template>
