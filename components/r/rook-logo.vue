<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/puajmo3yc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="puajmo3yc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rook-logo" /></template>
