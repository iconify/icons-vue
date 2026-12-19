<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lbn328b6w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lbn328b6w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:selection-foreground" /></template>
