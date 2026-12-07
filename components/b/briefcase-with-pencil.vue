<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ics001w3p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ics001w3p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:briefcase-with-pencil" /></template>
