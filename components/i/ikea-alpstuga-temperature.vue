<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u8ylbba7p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u8ylbba7p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:ikea-alpstuga-temperature" /></template>
