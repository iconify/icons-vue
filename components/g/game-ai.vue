<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/spsgh6gal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="spsgh6gal"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:game-ai" /></template>
