<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lhyj33bri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lhyj33bri"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:tooth" /></template>
