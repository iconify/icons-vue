<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sze7a36dz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sze7a36dz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:terminal" /></template>
