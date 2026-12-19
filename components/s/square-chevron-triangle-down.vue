<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wmunmabxd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wmunmabxd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-triangle-down" /></template>
