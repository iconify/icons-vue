<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r1r6o6wzp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="r1r6o6wzp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:x-octagon" /></template>
