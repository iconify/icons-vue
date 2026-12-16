<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/odzbnw0de.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="odzbnw0de"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:boxing-glove-gloss" /></template>
