<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iglkqy8mm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iglkqy8mm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:reframe-vertical-solid" /></template>
