<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pvh7bs1qm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="pvh7bs1qm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-user-fill" /></template>
