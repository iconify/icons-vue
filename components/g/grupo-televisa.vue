<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a4svoxb-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":728.713,"height":190.5};
const content = `<path class="a4svoxb-c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:grupo-televisa" /></template>
