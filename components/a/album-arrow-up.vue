<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q5gsy5taj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q5gsy5taj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:album-arrow-up" /></template>
