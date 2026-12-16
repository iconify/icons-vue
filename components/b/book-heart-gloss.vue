<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oox1wtjee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oox1wtjee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:book-heart-gloss" /></template>
