<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m6lj31wem.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="m6lj31wem"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:surprised-face-with-x-eyes-in-circle-outline" /></template>
