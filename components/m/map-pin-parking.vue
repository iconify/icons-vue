<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x1k3xpbng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x1k3xpbng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin-parking" /></template>
