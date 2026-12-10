<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gm5g63bwi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="gm5g63bwi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:flag-slash-thin" /></template>
