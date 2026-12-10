<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cqgeq7bdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="cqgeq7bdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-europe-thin" /></template>
