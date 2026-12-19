<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uh0yu6b8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uh0yu6b8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:fund" /></template>
