<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iu0wf45gu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iu0wf45gu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:keras-logo" /></template>
