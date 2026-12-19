<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-a72e5ej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l-a72e5ej"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin-plus" /></template>
