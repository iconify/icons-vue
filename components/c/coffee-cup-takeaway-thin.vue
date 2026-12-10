<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gvo4enbgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="gvo4enbgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:coffee-cup-takeaway-thin" /></template>
