<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b00g_2btr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b00g_2btr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-right-left-gloss" /></template>
