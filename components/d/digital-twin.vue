<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nt4qj0bjt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nt4qj0bjt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:digital-twin" /></template>
