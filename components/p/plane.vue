<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cjdn7hb3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cjdn7hb3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:plane" /></template>
