<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bu5zmvo_j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bu5zmvo_j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-clapperboard" /></template>
