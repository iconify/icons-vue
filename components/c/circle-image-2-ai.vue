<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kazw7cbgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kazw7cbgo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-2-ai" /></template>
