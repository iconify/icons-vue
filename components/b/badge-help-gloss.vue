<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7up3wbkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f7up3wbkf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:badge-help-gloss" /></template>
