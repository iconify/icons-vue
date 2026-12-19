<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/skl0q93dh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="skl0q93dh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-2" /></template>
