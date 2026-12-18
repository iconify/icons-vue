<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qq35-xbin.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qq35-xbin"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:squares-unite" /></template>
