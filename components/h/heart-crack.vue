<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xr7ocv-go.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xr7ocv-go"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heart-crack" /></template>
