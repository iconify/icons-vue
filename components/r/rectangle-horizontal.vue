<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wmmqhqbsl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wmmqhqbsl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:rectangle-horizontal" /></template>
