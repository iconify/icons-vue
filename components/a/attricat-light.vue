<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gx8ok_25f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="gx8ok_25f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:attricat-light" /></template>
