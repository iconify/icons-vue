<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmtu264um.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmtu264um"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:elephant-gloss" /></template>
