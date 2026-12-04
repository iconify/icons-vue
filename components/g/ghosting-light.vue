<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h10wy6krm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="h10wy6krm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:ghosting-light" /></template>
