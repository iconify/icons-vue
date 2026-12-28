<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rnnh8tooz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rnnh8tooz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:squares-unite" /></template>
