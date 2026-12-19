<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s8ibc4hna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s8ibc4hna"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-line-left" /></template>
