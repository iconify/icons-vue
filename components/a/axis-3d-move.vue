<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vhyn7eb8t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vhyn7eb8t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:axis-3d-move" /></template>
