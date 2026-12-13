<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ydt-ugs4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":199,"height":53};
const content = `<path clip-rule="evenodd" class="ydt-ugs4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:catia" /></template>
