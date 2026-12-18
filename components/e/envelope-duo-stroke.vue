<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7h8rlif.css';
import '../../css/m/m95ibccvh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sv7h8rlif"/><path class="m95ibccvh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:envelope-duo-stroke" /></template>
