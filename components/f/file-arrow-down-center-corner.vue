<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h9pl1_k2f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h9pl1_k2f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-arrow-down-center-corner" /></template>
