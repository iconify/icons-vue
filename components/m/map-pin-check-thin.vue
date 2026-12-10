<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n9mmmrbfv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="n9mmmrbfv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-check-thin" /></template>
