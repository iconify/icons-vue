<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vxypm784g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxypm784g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-search-corner" /></template>
