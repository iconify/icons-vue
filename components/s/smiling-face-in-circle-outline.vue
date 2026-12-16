<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pat-5abko.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="pat-5abko"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:smiling-face-in-circle-outline" /></template>
