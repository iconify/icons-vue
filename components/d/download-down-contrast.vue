<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s-t-1rwgu.css';
import '../../css/w/w0wwoqbpq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s-t-1rwgu"/><path class="w0wwoqbpq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-down-contrast" /></template>
