<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/keku1hb-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="keku1hb-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:stop" /></template>
