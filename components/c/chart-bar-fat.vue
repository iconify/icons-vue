<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/acbh9xbly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="acbh9xbly"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-bar-fat" /></template>
