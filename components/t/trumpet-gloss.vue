<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/if6l-bcxh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="if6l-bcxh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:trumpet-gloss" /></template>
